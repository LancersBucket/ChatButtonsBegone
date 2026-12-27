# Changelog
## v5.1.1
### Added
- Option to remove Channel Tabs (and Add Channel Button) from Titlebar [Title and Toolbar]
- Option to remove custom/replacemnt Emoji's from custom "Now Typing" Indicator [Miscellaneous]
- Remove Seasonal Events now also removes Checkpoint button in profile status menu [Miscellaneous]

### Fixed
- Having all Status Menu related options enabled (Remove "Clips" from Status Menu, Remove "Badges" from Status Menu, Remove "Orbs" from Status Menu) removes the extra empty box left over. If you still see it, enable 'Remove "Clips" from Status Menu' even if you don't have the option to get the effect.
- Removing "Edit Profile" removes from Avatar Wrapper popout as well

## v5.1.0
### Added
- Option to remove Clips dropdown from game activity section [Miscellaneous]
- Option to remove "Server Hub" from server channel list [Servers and Channels]
- Option to remove Vibe button from server VC list [Voice]

### Fixed
- Clan Tag now removes Clan Tags in Server Settings Member List when 'Remove in Member List' or 'Remove' is selected
- Clan Tag now removes Clan Tags in Server Mod View when 'Remove in Profile' or 'Remove' is selected
- User Status not removing properly
- Remove Chat/Typing Now Gradient not removing properly

## v5.0.5 - November 11th, 2026
### Added
- Remove Avatar Hover Tooltip [Profile Customizations]
- Remove Server List Scroll Bar [Servers & Channels]

### Fixed
- Clan Tag throwing a webpack warning
- Fix vcOnCallInvite webpack
- Fix botTags not applying

## v5.0.4 - October 23rd, 2026
### Fixed
- Plugin crash on update.

## v5.0.3 - October 23rd, 2026
### Added
- Remove Nitro Advertising:
    - Now removes per-server edit profile sidebar for users without Nitro
        - Users without Nitro can't use the menu anyway
    - Now removes "Share Nitro" buttons (nitro-pink)
- Option to remove "Show Friends List" [Title and Toolbar]

### Changed
- Converted Remove Profile Collection into a dropdown to allow for only in popup, only in DMs, or both
- Converted Remove Profile Wishlist into a dropdown to allow for only in popup, only in DMs, or both

### Fixed
- Remove Nitro Advertising: Profile Shop Button not removing properly
- Remove Profile Collection not removing properly
- Remove Profile Stats also removing profile collections

### Removed
- Option to remove Bookmark Button from the title bar
    - This option has been defunct for a while since it got merged into the inbox

## v5.0.2 - October 9th, 2026
### Added
- Option to remove "Add Super Reations" on reaction popup [Miscellaneous]
- Option to remove Orbs from profile status menu [Profile Customizations]

### Changed
- KNOWN ISSUE: Plugin search bar does not work.
    - This is a BetterDiscord issue and will be automatically resolved when it gets fixed upstream.

### Fixed
- Remove Nitro Advertising: Profile Popup "Edit Profile" Sidebar not removing properly
- Profile Stats Card not removing properly

## v5.0.1 - October 2nd, 2026
### Added
- You can now view this changelog, report an issue, or request a feature quickly from the bottom of the settings menu!
- Option to remove Server Boost Badge from users in the server member list [Miscellaneous]

### Fixed
- Remove "Clips" from Status Menu not removing properly
- VC - Invite to Voice selector leaking and removing the in-call control padding, popout, and full screen buttons 

## v5.0.0 - September 25th, 2026
### Added
- Changelog popup on plugin update (Hello there!)
- Option to remove Badges button from the profile status menu [Profile Customizations]

### Changed
- Overhauled plugin codebase so each setting is more modular. Also cleaned up how webpacks are named and organized. (Thanks zrodevkaan for the suggestion!) 
- Overhauled settings menu (again). Disable All Profile Customizations should now actually disable the toggles that it overwrites to prevent confusion.

### Fixed
- noQuests - Remove Quest attached to Avatar Wrapper area
- VC - Invite to Voice: also remove the in-call floating edge Invite control

### Removed
- Automatic migration support for versions less than 5.x.x

## v4.5.4 - September 17th, 2026
### Fixed
- Clan Tag not removing from friends list when 'Remove in Member List' or 'Remove' is selected
- Clan Tag not removing from DM's Profile View when 'Remove in Profiles" or 'Remove' is selected
- Soundboard Panel Button not removing properly

## v4.5.3 - August 28th, 2026
### Fixed
- Settings menu not properly displaying config state
- Settings not being applied if a "patch" is not present
- Clan Tag not removing all cases where it could be present
- Remove Notify Button not removing in threads as well
- DMs List Activity/Status Text and Friends Page User Info Sub-Status not removing properly
- Settings not searching

## v4.5.2 - August 18th, 2026
### Fixed
- Set Remove APP/BOT Tags and Profile Custom Status to disabled when updating to correct for a migration issue enabling them by default. If you need these settings you can re-enable again.
- Profile Custom Status removing edit status from profile popup

## v4.5.1 - August 18th, 2026
### Fixed
- Settings menu not properly displaying config state

## v4.5.0 - August 18th, 2026
### Added
- Options to remove items from message context menus [Message Actions]
    - Remove "Bookmark Message" Button
    - Remove "Create Reminder" Button
    - Remove "Apps" Button
    - Remove "Speak Message" Button
- Option to remove avatar cutouts (over background image) from user profiles [Profile Customizations]
- Option to disable Profile Custom Theme on profiles [Profile Customizations]
- Option to remove all profile customizations (marked with a (+)) [Profile Customizations]
- Option to remove Chat/Typing Now animated "Dots" [Miscellaneous]

### Changed
- Remove Profile Banner now displays a stock background color when removed rather than removing it entirely
- Changed Remove Profile Custom Status into a dropdown
    - Now supports removing it in just the popout profile, just the DM View Profile, or globally

### Fixed
- Nitro Upsell not removing properly
- Clan Tag not removing properly on specific removals
- Remove Quests not removing the Active Now quest prompt
- Remove Profile Stats Card "Remove in Popup Profile" also removing profile activity
- Remove Profile Custom Status not removing properly
- Fixed settings menu in anticipation of an upstream component update

## v4.4.1 - August 7th, 2026
### Fixed
- Remove Quests now removes new popup when users are clicked in server memberlists
- Remove Badges (NewOldProfiles compatability) also erronerously removing Arven's [CakeDay](https://betterdiscord.app/plugins/CakeDay) badge 
- Remove Avatar Decoration removing the avatar decoration inconsistently

## v4.4.0 - July 28th, 2026
### Added
- Option to remove "Clips" menu item from User Profile Status Menu [Profile Customizations]
- Option to remove the Stats card from User Profiles [Profile Customizations]
- Remove "Edit Profile" now has Compatibility option for use with NewOldProfiles [Profile Customizations]

### Fixed
- Remove User Activity Status not correctly applying for all cases when "Remove in Server Member list" is set
- Remove Badges not correctly applying in Compatibility with NewOldProfiles [Profile Customizations]

## v4.3.1 - July 22nd, 2026
### Added
- Option to remove "Pin" option from Channel Context Menu [Servers and Channels]

### Changed
- Tweaked aliases for settings search

### Fixed
- Remove "Pin" option from DM Context Menu not removing it from Group DMs as well
- Ensured consistent setting name style
- Remove Placeholder Text In Message Area not removing properly

## v4.3.0 - July 10th, 2026
### Added
- New settings menu with search bar
- Option to remove Custom Status subtitle from the VC list [Voice]
- Option to remove "Invite to Voice" from the VC list upon joining a VC [Voice]
- Option to remove the Activity Card in Popup/DM Profile Views [Profile Customizations]
- Option to remove Profile Frame Decorations from profiles [Profile Customizations]

### Fixed
- Remove Gift and Remove GIF impacting non-channelTextArea sections
- Remove Avatar Decoration and Profile Effects removing Nitro Shop previews
- Remove Message Input (Profile Popout) not removing input when opening profile from the member list
- Remove Edit Profile (Profile Popout) not removing when opening profile from the member list

## v4.2.2 - June 29th, 2026
### Added
- Backend ability to add Custom CSS styling to removed elements

### Fixed
- Remove I/O Chevrons now rounds the hard edge where the chevrons used to be
- NewOldProfiles compatability not working if no toggles are changed
    - Compatability is now disabled by default

## v4.2.1 - June 20th, 2026
### Added
- Option to remove Invite to Group DM button [Friends + Direct Messages]
- Option to remove Soundboard button in full-screen VC's [Voice] 

### Fixed
- NewOldProfiles Remove Badges compatability
- Voice VC buttons (above profile) not removing properly
- Remove Activity Section "Remove when empty" not in fact removing when it is empty

## v4.2.0 - June 15th, 2026
### Added
- Option to remove Pin button from DM context menu [Friends + Direct Messages]
- Option to remove Bookmarks button (2026-03-message-bookmarks variant 2) [Toolbar]
- Compatability support for NewOldProfiles. Supports:
    - Clan Tag [Profile Customizations]
    - Remove Profile Badges [Profile Customizations]

### Fixed
- Remove Profile Custom Status also removing self status making editing it impossible

## v4.1.1 - May 28th, 2026
### Added
- Option to remove APP/BOT/OP tags only in chat messages [Miscellaneous > Remove APP/BOT Tags]
- Option to remove "Live Now" stage notification on Channels List [Servers and Channels]
- Nitro Upsell now removes "Only with Nitro banner in Appearance and "Nitro Rewards" from connections [Miscellaneous]

### Fixed
- Remove Edit Profile button now works without Theme Attributes enabled

## v4.1.0 - May 19th, 2026
### Added
- Option to remove Default, Custom, and Activity status from the friends list [Friends + Direct Messages]
- Option to remove Edit Profile button from own profile view [Profile Customizations]
- Option to remove Activity section from Settings Context Menu [Miscellaneous]

### Changed
- Renamed 'Direct Messages' cateogry to 'Friends + Direct Messages'
- Moved Remove Custom User Status and Remove User Activity Status to [Friends + Direct Messages]
- Remove Nitro Upsell now removed the billing settings in the settings context menu rather than the main settings [Miscellaneous]
- Remove APP/BOT Tag now defaults to removing OP tag in threads as well
    - To revert this behavior switch the dropdown from 'Remove' to 'Keep Topic OP Tag'

### Fixed
- Remove "Add Reaction" now applies to "React to Post" on Topic Posts
- Remove Active Now's "Simplify" not removing every game detail
- Remove Placeholder Text also removing default text if channel is disabled (hiding disabled information)

### Removed
- Deprecated config migration support for versions older than v4.0.0

## v4.0.2 - May 6th, 2026
### Added
- Option to remove "Create Thread" suggestion when replying to a chain of 3 messages [Miscellaneous]
- Option to remove "Send Message"/Insta-DM from Profile view [Profile Customizations]

### Fixed
- Remove "Add Reaction" was removing message Stickers [Message Actions]
- Remove Nameplates [Profile Customizations]
    - Wasn't removing from Server Member List unless DMList was viewed first

## v4.0.1 - April 28th, 2026
### Changed
- Remove Gift Button [Chat Bar] and Remove Gif Button [Chat Bar] also remove their respective buttons in the profile quick DM message area

### Fixed
- Modules are now fetched on plugin start instead of every time styles are applied
    - This should reduce the amount of lag when enabling/disabling settings
- Remove Nitro Advertising not removing profile shop/gift button
- Remove APP/BOT Tags

## v4.0.0 - April 25th, 2026
### Added
- Option to remove "Was Here" from VC in Server Channels List [Voice]

### Changed
- Converted static selectors to lazy load to work with 

### Fixed
- Remove Shop Button

## v3.6.0 - April 9th, 2026
### Added
- Option to remove Last Meadow Button (see Remove Seasonal Events) [Miscellaneous]
- Option to remove "Add To Favorites" right click option (see Remove Nitro Advertising) [Miscellaneous]
- Option to remove "Show All" VC Button [Servers and Channels]
- Option to remove Unread Mentions and/or Messages Bars [Servers and Channels]

### Changed
- Merged Remove Checkpoint into Remove Seasonal Events [Miscellaneous]

## v3.5.4 - April 2nd, 2026
### Fixed
- Remove Reaction Button
- Remove Quests causing a plugin crashing 

## v3.5.3 - March 31st, 2026
### Added
- Remove Profile Banners [Profile Customizations]

### Fixed
- Remove Add Server and Discover not removing properly

## v3.5.2 - March 8th, 2026
### Fixed
- Remove Event Button removing the message editor box when using the InsertTimestamps plugin

## v3.5.1 - March 2nd, 2026
### Added
- Option to remove the "New Member" badge in servers [Miscellaneous]
- Option to to remove the Gradient that shows on Text Input and Typing Indicator [Miscellaneous]
    - Both scrolled and not scrolled

### Fixed
- Remove Nameplates removing Group DMs in DM list
- Remove Profile Collections leaving a gap

## v3.5.0 - February 18th, 2026
### Added
- Option to remove user's custom statuses [Miscellaneous]
- Option to remove user's status in profile view [Profile Customizations]
- Option to remove Toolbar Buttons [Title and Toolbar]
    - Threads Button
    - Notification Bell
    - Pins Button
    - Show/Hide Members Button
    - Voice Call Button
    - Video Call Button
    - Show/Hide User Profile Button

### Changed
- Renamed "Title Bar" category to "Title and Toolbar"

### Fixed
- Remove Clan Tag's "Member List" option also removing it in the profile view
- Remove Clan Tag removing it on the server's dropdown menu

## v3.4.4 - February 12th, 2026
### Fixed
- Plugin crashing if Remove Gif Button or Remove Emoji Button is active

## v3.4.3 - February 6th, 2026
### Fixed
- Gift Button removing InvisibleTypingButton and Send Button
- Add Reaction Button not removing properly

## v3.4.2 - February 5th, 2026
### Changed
- Nitro settings are now disabled by default

### Fixed
- Remove DM/Server Channel List Separator Semi-Smart Mode now considers the quest tab for the DM list
- Gift Button not removing properly

## v3.4.1 - January 29th, 2026
### Added
- Option to remove the "GIF" tag on user profiles that have an animated banner [Profile Customizations]
- Option to remove APP/BOT tags from APPs and BOTs [Miscellaneous]

### Fixed
- Active now's "Remove When Empty" breaking the rest of the settings

## v3.4.0 - January 24th, 2026
[@Zacam](https://github.com/Zacam) is now an official collaborator for Chat Buttons Begone!

### Added
- Option to remove the Library Tab [Direct Messages]
- Option to remove the I/O Button Chevrons in user area [Miscellaneous]
- Option to remove the Suggested Activity Button from the voice chat panel [Voice]
- Option to remove Server Channel List Settings Button [Servers and Channels] 

### Changed
- Remove Nameplate is now a dropdown
    - Show: Keep Nameplates
    - Remove in DMs/Members: Remove Nameplates in user lists
    - Remove in User Area: Remove Nameplate in self user area (bottom left)
    - Remove: Removes Nameplates everywhere

### Fixed
- Boost Bar not removing properly
- DM Quick Switcher not removing properly
- Invite Button removing the Open Chat button in VCs rather than the Invite Button
- Nitro Upsell not removing properly in the Edit Profile Page and the Profile Shop Button 

### Removed
- Automatic migration support for versions older than v3.0.0
- Support for desktop-land-and-learn

## v3.3.0 - January 23rd, 2026
Thanks [@Zacam](https://github.com/Zacam) for the help with getting Chat Buttons Begone to the BD Store!

### Added
- Option to remove the Game Collection in the profile popout [Profile Customizations]
- Option to remove the Wishlist in the profile popout [Profile Customizations]
- Option to remove "new" indicator in the server rail [Servers and Channels]
- Option to remove avatars from the server voice chat list [Voice]
- Option to remove "blocked message(s)" in chat [Miscellaneous]

### Changed
- Converted CSS selectors to use `BdApi.Webpack` to reduce the performance impact of CBB
- Renamed "Servers" category to "Servers and Channels"
    - Reorganized settings

### Fixed
- Crash when launching the plugin with no config file

### Removed
- Auto-updater
    - ChatButtonsBegone is on the Better Discord Store! Updates will now be handled through Better Discord.
    - You can no longer switch between update branches. desktop-land-and-learn (/b) is now deprecated.
- Option to enable Single Click File Select
    - Please use [SingleClickFileSelect](https://github.com/LancersBucket/SingleClickFileSelect) if you need this functionality
- Option to remove Super Reaction button
    - Button was moved from [Message Actions] into the emoji picker panel, so it didn't fit anymore

## v3.2.2 - December 25th, 2025
### Fixed
- Auto-updater not updating if the branch key is invalid

## v3.2.1 - December 21st, 2025
### Fixed
- Remove Server Banner not removing properly (thanks [@Zacam](https://github.com/Zacam)!)
- Remove Gift Button erroneously removing the accessibility send button

## v3.2.0 - December 20th, 2025
Special thanks to [@Zacam](https://github.com/Zacam) for their work on this update.

### Added
- Option to remove the "More" button in Message Actions [Message Actions]
- Option to remove the "Add Reaction" button that appears next to messages that already has reactions. [Message Actions]

### Changed
- Merged Browse Channels into Channels / Roles [Servers]

### Fixed
- Message Action options now works for all languages
- DM Header's Hide Button option now works for all languages [Direct Messages]
- Server options now works for all languages
- Voice options now works for all languages
- Hide Badges now works for all languages [Profile Customizations]

## v3.1.2 - December 18th, 2025
### Fixed
- Remove Gift Button not removing properly

## v3.1.1 - December 17th, 2025
### Fixed
- Plugin now works with newer Discord clients (Updated CSS class hashing)

## v3.1.0 - December 15th, 2025
Special thanks to [@Zacam](https://github.com/Zacam) for their work on this update.

### Added
- Option to remove the "Add Reaction" button on a message with reactions [Message Actions]

### Changed
- Moved Add Server setting to [Servers]
- Moved Discover setting to [Servers]
- Moved Game Activity Panel setting to [Voice]
- Combined both Snowsgiving and Discord's Birthday Tab into "Seasonal Events" [Miscellaneous]
- Renamed "Remove Avatar Reply/React Popover" to "Remove Status Reply/React Popover" [Miscellaneous]

### Fixed
- Remove Gift button not removing properly
- Remove App Launcher removing other chatbar buttons
- Remove Server Guide not removing properly
- Remove Event Button not removing properly
- Remove Shop Buttion not removing properly
- Remove Avatar Decoration not removing properly
- Reduced the amount of CSS statements needed for Nitro Upsell
- Remove Status Popover not removing properly

### Removed
- Option to remove Edit Image
- Option to remove Snowsgiving
- Option to remove Discord's Birthday Tab
- Option to remove Status Nudge Popup

## v3.0.3 - December 12th, 2025
### Fixed
- Gift button not removing properly

## v3.0.2 - December 5th, 2025
### Fixed
- Remove Checkpoint compatability with other plugins (OldTitlebar, Collapsible UI, etc.)

## v3.0.1 - December 4th, 2025
### Added
- Option to remove the new Discord Checkpoint button

### Fixed
- Invite Button not removing properly (thanks [@Zacam](https://github.com/Zacam)!)
    - Now is language agnostic

## v3.0.0 - Novemeber 17th, 2025
Migration to https://github.com/LancersBucket/ChatButtonsBegone

## v2.17.3 - November 17th, 2025
### Changed
- Added flow to migrate to the new repo
    - The new repo is now located at https://github.com/LancersBucket/ChatButtonsBegone. Please direct all new Issues and PRs there.

## v2.17.2 - November 16th, 2025
### Fixed
- Inbox not removing properly

## v2.17.1 - November 11th, 2025
### Added
- Option to remove Profile Effects (Animated Overlays) [Profile Customizations]

### Fixed
- Remove Nameplate not removing nameplates
- Core toggles triggering a style refresh

## v2.17.0 - November 5th, 2025
### Added
- Support for multiple update channels to prevent breakage for people with certain experiments [Core]
    - Sub-channels will be updated less frequently, so please check the main branch often for the latest updates
- Added update channel 'desktop-land-and-learn' for the experiment of separating DMs into its own button
    - Updates on this channel will have /b at the end (i.e. v2.17.0/b)

### Fixed
- Discover button toggle removing DM/Server List Separator
- Erroneous console output 

## v2.16.0 - October 19th, 2025
### Added
- Option to remove the activity panel above the profile bar that shows what you are playing [Miscellaneous] (thanks [@MisansProducts](https://github.com/MisansProducts)!)
- No Quests now also removes the quest tab in the DM List [Miscellaneous] (thanks [@Zacam](https://github.com/Zacam)!)

### Fixed
- Added another check for the gift button

## v2.15.6 - October 9th, 2025
### Fixed
- Gift button not removing properly

## v2.15.5 - October 4th, 2025
### Fixed
- Reverted change in v2.15.4 which erroneously removed the accessibility send button 

## v2.15.4 - October 3th, 2025
### Fixed
- Gift button not removing properly

## v2.15.3 - September 27th, 2025
### Added
- Option to remove Status Change Nudge [Miscellaneous] (thanks [@Zacam](https://github.com/Zacam)!)
### Fixed
- Chatbar options resetting to false each update

## v2.15.2 - September 24th, 2025
### Added
- New dropdown option in Active Now to remove the section when it is empty [Direct Messages]
    - Also added dropdown option to remove the section when empty, simplify otherwise 

## v2.15.1 - September 10th, 2025
### Added
- Option to remove the naviagation (forward/back) buttons [Title Bar]
### Fixed
- Some message action buttons not removing properly 

## v2.15.0 - September 9th, 2025
### Changed
- Moved Chat Bar options (Attach Button, Gift Button, etc.) into their own category [Chat Bar]
- Nitro Upsell now removes Nitro advertisement in the Appearance settings [Miscellaneous]
- Updated codebase to remove dependence on deprecated BD functions
- Switched to BD's native logging class and reduced unneeded console output

### Removed
- Option to enable debugging

## v2.14.4 - September 1st, 2025
### Added
- Option to remove seperator bar from DM/Server channel list [Miscellaneous]

### Changed
- Rearranged Server settings to be more consistant with how they appear in the client

## v2.14.3 - August 25th, 2025
### Changed
- Nitro Upsell now removes more content across Discord [Miscellaneous] (thanks [@Zacam](https://github.com/Zacam)!)
- Tweaked dropdown menu options to be more explicit in what they remove
- Changed language to consistently use "remove" instead of "hide"

## v2.14.2 - August 22nd, 2025
### Fixed
- Chatbar buttons not removing properly

## v2.14.1 - August 20th, 2025
Special thanks to [@Zacam](https://github.com/Zacam) for their work on this update.
### Added
- Option to remove Members button from channel list [Servers]

### Changed
- Rearranged Server settings to be more consistant with how they appear in the client

### Fixed
- Main chat buttons not removing properly
- Server Boosts button not removing properly
- Channels & Roles button not removing properly
- Solo VC Invite not removing properly

## v2.14.0 - August 16th, 2025
Special thanks to [@Zacam](https://github.com/Zacam) for their work on this update.
### Added
- Option to remove the server channel list shop button [Servers]
- Option to remove the server banner [Servers]
- Option to remove the panel that appears for Invite/Start Activity when user is the only one in a voice chat [Voice]

### Fixed
- Per channel server invite button not removing in all cases

## v2.13.2 - August 13th, 2025
### Added
- Option to customize the DM list header [Direct Messages]
    - Show: Keeps it
    - Hide Button: Hides the "Create DM" button
    - Hide Text: Hides the "Direct Message" text
    - Remove: Removes both the text and button

### Fixed
- Plugin now checks for updates even if there is a constructor error, reducing the need to manually update.

## v2.13.1 - August 10th, 2025
### Fixed
- Migrator issues

## v2.13.0 - August 10th, 2025
### Added
- Event hijacker system to support modifications beyond CSS changes
- Option to change the attach button back to a single click for the file select popup [Miscellaneous]
- Profile Customizations cateogry

### Changed
- Moved Nameplates, Clan Tag, Avatar Decorations, and Profile Badges into the new Profile Customizations category

## v2.12.5 - August 3rd, 2025
### Fixed
- Title Bar removing unrelated text

## v2.12.4 - July 29th, 2025
### Fixed
- Updating from versions < v2.11.0 will now load properly
- Title Bar not removing 

## v2.12.3 - July 28th, 2025
### Fixed
- Attach button not being removed (thanks [@Zacam](https://github.com/Zacam)!)
- Removed temporary fix for BetterDiscord styling

## v2.12.2 - July 22nd, 2025
### Added
- Option to remove Profile Badges [Miscellaneous]

### Fixed
- Boost Bar should be properly removed again (thanks [@Zacam](https://github.com/Zacam)!)
- Errors now properly output in the console even if Enable Debugging is disabled.

## v2.12.1 - July 19nd, 2025
### Fixed
- Config migrator now correctly migrates configs from < v2.10.0
- Voice options work again

## v2.12.0 - July 18th, 2025
### Added
- Converted some settings into dropdowns, expanding their capabilities
    - Merged "Remove Active Now" and "Simplify Active Now" into "Active Now" [Direct Messages]
        - Show: Keeps Active Now
        - Simplify: Simplifies Active Now
        - Remove: Removes Active Now
    - Enhanced "Remove Clan Tag" into "Clan Tag" [Miscellaneous]
        - Show: Keeps Clan Tags
        - Member List: Removes Clan Tags in Server/DM members lists and messages
        - Profile: Removes Clan Tags in profiles
        - Global: Removes Clan Tags entirely
- Option to modify Avatar Decorations [Miscellaneous]
    - Show: Keeps Avatar Decorations
    - Member List: Removes Avatar Decorations in Server/DM members lists and messages
    - Profile: Removes Avatar Decorations in profiles
    - Global: Removes Avatar Decorations entirely

### Changed
- Remove Discord Shop Tab [Direct Messages] now also removes shop button in profile view. (thanks [@Zacam](https://github.com/Zacam)!)

### Fixed
- Issue with config migration where it could overwrite certain config settings

## v2.11.1 - July 10th, 2025
### Fixed
- Update checker should work again
    - **NOTE: USERS WITH v2.11.0 WILL NEED TO MANUALLY UPDATE TO v2.11.1+**
- Boost Bar should be properly removed again (thanks [@Zacam](https://github.com/Zacam)!)

## v2.11.0 - July 9th, 2025
### Added
- Option to enable better console debugging [Core Settings]
    - Enhanced logging and debugging throughout the plugin
- Plugin now checks for updates before fully running, allowing the user to update even if the plugin is broken

### Changed
- Renamed Update Settings to Core Settings

### Fixed
- (Better)Discord should now load faster when opening the app with ChatButtonsBegone enabled
- Plugin load issue (thanks [@Zacam](https://github.com/Zacam)!)

## v2.10.1 - July 8th, 2025
### Added
- Remove Nitro Advertisting [Miscellaneous] now removes Nitro advertising from the per-server profile page

### Changed
- Cleaned up legacy code to ensure future Discord and BD version compatability (thanks [@Zacam](https://github.com/Zacam)!)

## v2.10.0 - June 18th, 2025
### Added
- Config migration system to allow for relocation of settings while preserving its state.
- Option to Simplify the Active Now Section [Direct Messages]
    - Removes all Active Now insets for Twitch (thanks [@Zacam](https://github.com/Zacam)!) and Rich Presence
- Option to remove Discord Quest related things [Miscellaneous] (thanks [@Zacam](https://github.com/Zacam)!)

## v2.9.0 - June 3rd, 2025
### Added
- Option to remove Server Guide [Servers]
- Option to remove Event Button [Servers]
- Option to remove Channels & Roles Button [Servers]
- Option to remove Browse Channels Button [Servers]
- Option to remove Server Boosts Button [Servers]
- Option to remove Clan Tags [Miscellaneous]

### Changed
- Moved Nameplates toggle Miscellaneous, as it applies to the member list in both Servers and DMs now
    - You will need to re-enable the setting if you had it enabled before

## v2.8.2 - May 15th, 2025
### Fixed
- Main chat bar toggles not saving toggle state on change
- GIF, Emoji, Sticker, and App Launcher buttons not removing

## v2.8.1 - May 9th, 2025
### Fixed
- Nameplate toggle not removing nameplates (thanks [@Zacam](https://github.com/Zacam)!) 
    - Made the CSS injection a looser rule to hopefully make it more resistant against client side changes

## v2.8.0 - May 7th, 2025
### Added
- Option to remove the Title Bar "Locator" Text [Title Bar]

### Fixed
- Nameplate toggle not removing nameplates

### Changed
- Moved Placeholder Text to Miscellaneous instead of Message Actions
    - You will need to re-enable the setting if you had it enabled before
- Reworded and rewrote setting name and descriptions
- Renamed Toolbar category to Title Bar
- Reordered the chat bar options to match how they appear in Discord

## v2.7.0 - May 2nd, 2025
### Added
- After this version, if there is a new version of the plugin, it will now prompt for an update (thanks [@MisansProducts](https://github.com/MisansProducts)!)
    - This functionality can be disabled with the Check For Updates toggle [Update Settings]

## v2.6.0 - May 1st, 2025
### Added
- Option to remove placeholder "Message ..." in message bar [Message Actions] (thanks [@Zacam](https://github.com/Zacam)!) 
- Option to remove "Add a Server" and "Discovery" button [Miscellaneous] (thanks [@Zacam](https://github.com/Zacam)!) 

### Changed
- Moved some settings from "Channel List" and "Miscellaneous" into new "Server List" category
    - You will need to re-enable any settings that were moved
        - Boost Bar
        - Invite Button
        - Acitivities Section
        - Nameplates
- Settings categories are now collapsed by default
    - This should help with finding the settings you need

## v2.5.2 - April 28th, 2025
### Added
- Remove Nameplates toggle now remove nameplates in the DM list (thanks [@Zacam](https://github.com/Zacam)!) 
### Fixed
- Fixed Nameplates toggle removing member name too (thanks [@Zacam](https://github.com/Zacam)!)

## v2.5.1 - April 25th, 2025
### Fixed
- Erroneous github and github_raw links.

## v2.5.0 - April 23rd, 2025
### Added
- Option to remove the "Edit Image with Apps" button when hovering over images [Message Actions]
- Option to remove Nitro advertisements not covered by other settings [Miscellaneous]
    - Currently only covers the profile editing menu

## v2.4.0 - April 20th, 2025
### Added
- Option to remove the Quick Switcher in the DM list (Find or start a conversation search box) [Direct Messages]
- Option to remove the Active Now section in the DM list [Direct Messages]
- Option to remove the Avatar Popover buttons (Buttons that appear when hovering over a user's profile picture) [Miscellaneous]
- Option to remove Nameplates from members in the server member list [Miscellaneous]

## v2.3.0 - April 18th, 2025
### Added
- New option to disable the Activities section in server member lists [Miscellaneous]

### Changed
- Options related to Nitro are now all enabled by default
- Options not realted to Nitro are not all disabled by default

### Fixed
- Future additions are now propery added to the config file

## v2.2.0 - March 4th, 2025
### Added
- Made setting categories collapsable
- Re-added Channel category options

### Fixed
- Compatability with Invisible Typing Indicators (thanks [@Zacam](https://github.com/Zacam)!)

## v2.1.0 - February 24th, 2025
### Changed
- Renamed plugin to ChatButtonsBegone to prepare for BetterDiscord upload and ensure no conflicts with RemoveChatButtons

## v2.0.3 - February 17th, 2025
### Fixed
- Typo causing Quick Reactions to not be disabled when toggled

## v2.0.2 - February 15th, 2025
### Fixed
- Quick Reaction icons hidden when toggle is disabled
### Removed
- Removed all Channel section toggles (these will be added back in a future update)

## v2.0.1 - February 14th, 2025
### Added
- Seperated Quick Reactions and Add Reaction as two different toggles
### Fixed
- Quick Reactions not being removed when toggled
### Removed
- Temporarily removed Boost Bar toggle (this will be added back in a future update)

## v2.0.0 - February 13th, 2025
- Rewrote the plugin to remove the dependency on ZeresPluginLibrary
