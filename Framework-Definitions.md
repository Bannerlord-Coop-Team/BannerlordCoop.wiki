[AllowedThread](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/development/source/Common/Util/AllowedThread.cs) - [Example](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/development/source/GameInterface/Services/MobilePartyAIs/Patches/MobilePartyAIPatches.cs#L42)
- Skips patches on this thread through [CallOriginalPolicy](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/development/source/GameInterface/Policies/CallOriginalPolicy.cs)
- Nesting supported

AutoSync - [Example](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/development/source/GameInterface/Services/MobilePartyAIs/MobilePartyAiSync.cs)
- Server automatically sends value updates to the client
- Supports custom policies, likely not needed for what you are doing

[GameThread](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/development/source/Common/GameThread.cs#L14C14-L14C25) - [Example](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/blob/development/source/GameInterface/Services/MobilePartyAIs/Handlers/MobilePartyAiHandler.cs#L76)
- Runs functions on the game thread
- Required for mutations applied from the network. Since the network thread is separate from the game thread, [AccessViolationExceptions](https://learn.microsoft.com/en-us/dotnet/api/system.accessviolationexception?view=net-10.0#remarks) can happen at random times.
