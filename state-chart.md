# SiraFlow State Chart Diagram

```mermaid
stateDiagram-v2
    [*] --> NotClockedIn

    state NotClockedIn {
        state Idle
        Idle --> ClockingIn : Scan QR / GPS / Manual Entry
    }

    ClockingIn --> ClockedIn : Clock In Successful
    ClockedIn --> OnBreak : Start Break
    OnBreak --> ClockedIn : End Break

    ClockedIn --> ClockingOut : Initiate Clock Out
    ClockingOut --> ClockedOut : Clock Out Successful

    ClockedOut --> AttendanceLogged : Log Stored in DB

    state AttendanceLogged {
        state PendingApproval : Pending Approval
        PendingApproval --> Approved : Employer Approves
        PendingApproval --> FlaggedSuspicious : Location Mismatch
        FlaggedSuspicious --> Approved : Supervisor Override
        FlaggedSuspicious --> Rejected : Log Rejected
    }

    Approved --> PayrollCalculated : Overtime + Bonuses Applied
    PayrollCalculated --> PayrollPending : Ready for Approval

    PayrollPending --> PayrollApproved : Employer Approves
    PayrollApproved --> PaymentProcessing : Initiate Payout

    PaymentProcessing --> PaymentSuccessful : API Success
    PaymentProcessing --> PaymentFailed : API Failure

    PaymentSuccessful --> [*]
    PaymentFailed --> PayrollPending : Retry Required
    Rejected --> [*]
```
