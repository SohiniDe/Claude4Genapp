# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

GenApp is IBM's CICS general insurance sample application (upstream: github.com/cicsdev/cics-genapp). It is a z/OS application: COBOL programs using EXEC CICS and EXEC SQL (Db2), a BMS map for the 3270 UI, JCL to build and deploy it, and Workload Simulator scripts. Everything lives under `base/`. There is no local build, lint, or test tooling. Nothing here compiles or runs on Windows; it is edited here and built on z/OS.

## Build / deploy / test workflow

All of this runs on z/OS. The docs in `base/*.md` describe the flow (Installation, Building, Testing):

1. **Install**: `base/bin/install.sh` (run in USS) allocates `<userid>.GENAPP.{CNTL,EXEC,SRC,WSIM}` PDSEs and copies the matching `base/` directories into them. It also copies `data/*.txt` to the sequential data sets `KSDSCUST.TXT` and `KSDSPOLY.TXT`. Without USS, the per-directory READMEs describe FTP transfer. Those FTP instructions list files by name, so a new source or JCL file must be added to the `put` list in `src/README.md` or `cntl/README.md` (and to the file count stated there).
2. **Customize**: `EXEC 'userid.GENAPP.EXEC(CUST1)'` (`base/exec/cust1.rexx`) substitutes site values (HLQs, Db2 SSID, CSD name, and so on) into the JCL templates. JCL in `base/cntl/*.jcl` is a template that uses `<PLACEHOLDER>` tokens such as `<COBOLHLQ>`, `<SOURCEX>`, and `<DB2CCSID>`. CUST1 writes customized copies to the CNTL library with an `@` prefix, for example `@COBOL`. Edit the templates, never the `@` copies. If you add a new `<TOKEN>`, it must also be defined and `VPUT` in `cust1.rexx` and handled in `mac1.rexx`.
3. **Build** (the order matters, from `Building.md`): `@ADEF121` (VSAM) → `@ASMMAP` (BMS maps, RC=4 is expected) → `@CDEF121` (CSD resources, group list `GENALIST`) → `@COBOL` (compile) → `@DB2CRE` (Db2 objects and data) → `@DB2BIND`. The optional `@SAMPNCS` and `@SAMPTSQ` start the named counter and shared TSQ servers (pool `GENA`). `@DB2DEL` drops the database so you can rebuild.
4. **Test**: there are no automated tests. Validate manually on a 3270 terminal by following `base/Testing.md`. Run `LGSE` first, then use `SSC1` for customers (customers 1-10 are in the sample data) and `SSP1` to `SSP4` for the policy types. `base/wsim/*.txt` are Workload Simulator scripts for load and automation, not unit tests.

COBOL compile options are set in `cobol.jcl` (`NODYNAM RENT APOST CICS`, with `CODEPAGE` from `DB2CCSID`). Source members are named without extension on z/OS, so `lgacus01.cbl` is member `LGACUS01`. `LINK` targets and program names must match the uppercase member names.

## Architecture

Three-tier COBOL application connected with `EXEC CICS LINK ... COMMAREA`. Program names encode the tier and operation.

`LG` + operation letter + entity + tier suffix:

- Operation: `A` add, `I` inquire, `U` update, `D` delete.
- Entity: `CUS` customer or `POL` policy, then `DB` or `VS` for the data tier.
- Tier suffix: business logic ends `...01` (`LGICUS01`, `LGAPOL01`), data management ends `DB01` or `VS01` (`LGICDB01`, `LGAPVS01`).

Call chain:

```
SSC1 / SSP1-4 transaction
  → LGTESTC1 (customer) / LGTESTP1-4 (motor, endowment, house, commercial)   presentation, BMS map SSMAP
    → LG{A,I,U,D}{CUS,POL}01                                                  business logic
      → LG{A,I,U,D}{C,P}DB01                                                  Db2 data tier
        → LG{A,U,D}{C,P}VS01                                                  VSAM data tier (add, update, delete only)
```

- Customer add goes `LGACUS01` → `LGACDB01`, which links to `LGACVS01` (VSAM) and `LGACDB02` (adds the customer's password to the security table). Policy delete and update follow the same Db2 → VSAM pattern (`LGDPDB01` → `LGDPVS01`, `LGUPDB01` → `LGUPVS01`).
- **Two-phase commit is intentional**: the Db2 write happens first and VSAM is updated by a linked program in the same unit of work. If the VSAM update fails, Db2 rolls back. The VSAM file exists only to demonstrate this, so keep both writes in the same UOW when changing the data tier.
- **Shared COMMAREA**: every program passes the same structure from `src/lgcmarea.cpy`. It is a 6-byte `CA-REQUEST-ID`, a 2-digit return code, and a 10-digit customer number, followed by a 32482-byte `CA-REQUEST-SPECIFIC` area. That area is `REDEFINES`d per request type: customer, customer security, or policy (with sub-redefines for endowment, house, motor, commercial, and claim). A change to this copybook affects almost every program, so recompile all of them. `lgpolicy.cpy` and `pollook.cpy`/`polloo2.cpy` are other shared copybooks. The `soa*.cpy` files are the web-service request and response layouts used by the web services assistant jobs (`@WSA*`).
- **Error reporting**: each program ends with a `WRITE-ERROR-MESSAGE` paragraph that links to `LGSTSQ`. `LGSTSQ` writes to the `GENAERRS` TSQ, so Db2 and VSAM failures show up there. `GENACNTL` holds the customer-number range and is initialized by `LGSETUP` (transaction `LGSE`).
- **Customer number allocation** can use a named counter (`EXEC CICS GET COUNTER`, pool `GENA`) or Db2. Policy numbers always come from Db2.
- **Optional components**: named counter server, shared TSQs and coupling facility, business events (`event-bindings/Transaction_Counters.evbind`, with `LGASTAT1`/`LGWEBST5` updating transaction counters), web services (`@CDEF124`, `@WSA*`), a CICS topology (`@CDEF122`/`123`, CICSPlex SM) and Workload Simulator. The base single-region setup needs only VSAM and Db2.
- VSAM keys: customer `KSDSCUST` is the first 10 chars. Policy `KSDSPOLY` is 21 chars, the type letter (`C`/`E`/`H`/`M`) plus the 10-char customer number plus the 10-char policy number.

## Where things are

- `base/src/` - COBOL (`.cbl`), copybooks (`.cpy`), the BMS map (`ssmap.bms`), and `linkparm.txt` (link-edit parameters)
- `base/cntl/` - JCL templates (see the table in `base/Reference.md`)
- `base/exec/` - REXX: `cust1.rexx` (JCL customization, the entry point) sets the ISPF variables, and `mac1.rexx` is the ISPF edit macro that reads them (`VGET`) to substitute the `<TOKEN>`s in each member
- `base/data/` - VSAM seed data (fixed-width records, LRECL 225 for customers and 64 for policies)
- `base/wsim/` - Workload Simulator scripts and input value lists
- `base/Reference.md` - lists the supplied jobs, transactions, programs, and CICS resources. It is incomplete: it omits `LGACDB02` and the `LGUC*` and `LGUPVS01` programs that exist in `src/`. Update it when adding programs.

## Conventions

- Source is fixed-format COBOL (columns 7-72) with an IBM copyright header. Files are ASCII in the repo and are converted to EBCDIC on transfer (`cp -T` in `install.sh`, or ASCII-mode FTP). Do not use characters outside plain ASCII, and keep lines at 80 columns or fewer to match LRECL=80.
- Keep `.cbl`/`.cpy` extensions in the repo. `install.sh` copies by those globs (`*.bms`, `*.cbl`, `*.cpy`, `*.txt`).
