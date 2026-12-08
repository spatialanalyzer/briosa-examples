# Prepare SpatialAnalyzer

## Open an empty job

Use Windows x64 with **SpatialAnalyzer 2026.1.0529.7** and its SDK installed and
licensed. Install **Briosa Server 0.13.0** using the
[Briosa Installer](https://briosa.dev/docs/releases).

Open SA with an empty job. The example creates its own collection and two points
in a group named `Points`: P1 at (0, 0, 0) and P2 at (3, 4, 0). Their distance is
5 in SA's current length unit. Construction and reading use the current working
frame; the program does not change your units or frame.

Each variant uses a different collection, so you can try all four in the same job:

| Example | Collection |
| --- | --- |
| .NET | `BriosaDotnetDemo` |
| TypeScript | `BriosaTypeScriptDemo` |
| Python | `BriosaPythonDemo` |
| Direct gRPC | `BriosaGrpcDemo` |

The points stay in SA when the program finishes. Before repeating the same
example, use a fresh empty job or change the collection name at the top of the
program to an unused name.

Run one example at a time. Use one running SA instance that owns SDK communication,
and leave the job, units, and working frame unchanged while the program runs.

## Language clients

The .NET, TypeScript, and Python examples start their own Briosa server, connect
to the already-open SA application, and clean up when finished. Stop any SDK
session you started in Control Center before running one of these examples.

Server 0.13.0 reads both the activated SDK version and the connected SA version
when it connects, so you set nothing before running an example. If Server
0.13.0 reads a recognized version other than 2026.1.0529.7, Connect fails even
if a saved value names the target. Make sure SA 2026.1.0529.7 is the first SA
instance you open, then run the example again. If the version text is
unrecognized, verify which SA instance owns SDK communication before setting
or reusing a saved value.

The client discovers the matching installed server; no server-path environment
variable is needed. Applications for other SA releases use that target's package
and their own configuration. See [installation selection](https://briosa.dev/docs/deployment/installation-selection)
for explicit per-application choices.

### Saved SA version (fallback and older servers)

On Server 0.12.0 or 0.13.0, a saved connected SA version is needed only when
the server cannot recognize the version text SA returns (server log event 1204,
`ConnectedSaVersionUnrecognized`). Servers 0.10.x and 0.11.x always need a
saved connected SA version. In either case, check the running SA version and
which instance owns SDK communication, then set these **in the PowerShell
terminal where you will run the example**:

```powershell
$env:Briosa__SpatialAnalyzer__Identity__ConnectedSpatialAnalyzer__OperatorAttestation__Version = '2026.1.0529.7'
$env:Briosa__SpatialAnalyzer__Identity__ConnectedSpatialAnalyzer__OperatorAttestation__Reference = 'local-sa-version-check'
```

The reference labels your actual verification; use a non-sensitive reference of
your own if you keep a verification record. These values apply to processes
launched from this terminal, not every application on the machine. On Servers
0.12.0 and 0.13.0, a version the server reads itself takes precedence over them.

If startup reports a version mismatch or missing identity evidence, see
[Become ready](https://github.com/spatialanalyzer/briosa/blob/v0.13.0/targets/2026.1.0529.7/docs/operations/control-center.md#become-ready)
in the Control Center guide. Control Center's saved connection settings apply to
servers it launches; they are not automatically applied to servers launched by
the language clients.

## Direct gRPC

For the raw gRPC example, use **Briosa Control Center** from the matching
installation. Select **Start server**, **Start SDK**, and **Connect**, and wait
for **Ready for commands**. With Server 0.12.0 or 0.13.0, you do not need to
save the connected SA version in **Connection setup**. Save it there, with the
server stopped, only in the fallback case above or when you use Server 0.10.x
or 0.11.x.

Copy the endpoint shown by Control Center into `GrpcChannel.ForAddress(...)`
in [Program.cs](../point-inspection/grpc/Program.cs). Keep the endpoint local.

The example uses this existing connection and leaves it running. When finished,
use **Stop server** in Control Center; SA remains open.
