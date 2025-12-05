# CLAUDE.md - Bot-Moley Codebase Guide

This document provides AI assistants with comprehensive context about the Bot-Moley Discord bot codebase.

## Project Overview

**Bot-Moley** is a French-language Discord bot designed to facilitate vehicle sales management through interactive forms. The bot uses Discord's modern slash commands and modal (popup form) system to collect and log vehicle sale information.

### Primary Purpose
- Manage vehicle sales transactions through two-part forms
- Log completed sales to a designated Discord channel
- Provide administrative utilities for server management

### Technology Stack
- **Python 3.x**
- **discord.py 2.4.0** - Modern Discord API wrapper with slash commands support
- **Flask 3.1.0** - Lightweight web server for keep-alive functionality
- **python-dotenv 1.0.1** - Environment variable management

## Repository Structure

```
Bot-Moley/
├── bot.py              # Main bot logic, commands, and event handlers
├── keep_alive.py       # Flask server to prevent bot shutdown on free hosting
├── requirements.txt    # Python dependencies
└── .env               # Environment variables (not tracked in git)
```

### File Descriptions

#### `bot.py` (154 lines)
The core bot file containing:
- Bot initialization and configuration (lines 1-22)
- Vehicle sale form system using Discord UI modals (lines 24-90)
- Administrative commands: `/say`, `/vente`, `/mp` (lines 91-143)
- Event handlers and bot startup logic (lines 144-154)

**Key Components:**
- `VenteVehiculeModal1`: First part of sale form (seller, buyer, vehicle name)
- `VenteVehiculeModal2`: Second part of sale form (type, plate, date/time)
- `OpenVenteVehiculeModal2`: View with button to open second modal
- `VenteVehiculeView`: Initial view with button to start form process

#### `keep_alive.py` (15 lines)
Simple Flask server that:
- Runs on port 8080 in a separate thread
- Provides a health check endpoint at `/`
- Prevents bot from sleeping on platforms like Replit or Railway

#### `requirements.txt` (24 dependencies)
Core dependencies:
- `discord.py==2.4.0` - Discord bot framework
- `Flask==3.1.0` - Web server for keep-alive
- `python-dotenv==1.0.1` - Environment variable loading
- Various supporting libraries for HTTP, async operations, etc.

## Configuration

### Environment Variables
Required in `.env` file:
```
DISCORD_TOKEN=your_bot_token_here
```

### Bot Configuration
Hardcoded in `bot.py`:
- **Command Prefix**: `?` (for legacy commands)
- **Log Channel ID**: `1347731990752788510` (line 22)
- **Intents**: Default + message_content + members

### Permissions Required
The bot needs:
- Read Messages/View Channels
- Send Messages
- Embed Links
- Use Slash Commands
- Administrator permission for admin commands

## Bot Features

### 1. Vehicle Sale Form System (`/vente`)
**Purpose**: Collect vehicle sale information through a structured two-part form

**Flow**:
1. Admin runs `/vente` command
2. Bot posts embed with "Remplir le formulaire" button
3. User clicks button → Modal 1 appears (seller, buyer, vehicle name)
4. After submission → "Continuer la vente" button appears
5. User clicks → Modal 2 appears (type, plate, date/time)
6. Final submission → Formatted embed sent to log channel

**Key Details**:
- Forms are ephemeral (only visible to user filling them)
- 180-second timeout on buttons (3 minutes)
- Requires administrator permissions to trigger
- Logs to channel defined by `CHANNEL_ID`

### 2. Say Command (`/say`, `?say2`)
**Purpose**: Make the bot repeat a message

**Variants**:
- `/say` - Slash command version
- `?say2` - Legacy prefix command (deletes trigger message)

**Permissions**: Administrator only

### 3. Direct Message Command (`/mp`)
**Purpose**: Send private messages to users via bot

**Usage**: `/mp @user message`

**Error Handling**:
- Catches `discord.Forbidden` (user has DMs disabled)
- Catches `discord.HTTPException` (other errors)

**Permissions**: Administrator only

## Development Guidelines

### Code Style Conventions

1. **Language**: Comments and strings are in French
2. **Naming Conventions**:
   - Classes: PascalCase (e.g., `VenteVehiculeModal1`)
   - Functions: snake_case (e.g., `keep_alive`)
   - Constants: UPPER_SNAKE_CASE (e.g., `CHANNEL_ID`)
3. **Indentation**: 4 spaces (standard Python)
4. **Imports**: Grouped logically at top of file

### Discord.py Patterns

#### Modals (Forms)
```python
class MyModal(discord.ui.Modal, title="Form Title"):
    def __init__(self):
        super().__init__(title="Display Title")
        self.add_item(discord.ui.TextInput(label="Field", placeholder="Hint"))

    async def on_submit(self, interaction: discord.Interaction):
        # Access values via self.children[index].value
        value = self.children[0].value
        await interaction.response.send_message("Done!")
```

#### Views (Button Containers)
```python
class MyView(discord.ui.View):
    def __init__(self):
        super().__init__(timeout=180)

    @discord.ui.button(label="Click Me", style=discord.ButtonStyle.primary)
    async def my_button(self, interaction: discord.Interaction, button: discord.ui.Button):
        await interaction.response.send_modal(MyModal())
```

#### Slash Commands
```python
@bot.tree.command(name="command", description="Description")
@app_commands.describe(param="Parameter description")
@app_commands.checks.has_permissions(administrator=True)
async def command(interaction: discord.Interaction, param: str):
    await interaction.response.send_message("Response")

@command.error
async def command_error(interaction: discord.Interaction, error):
    if isinstance(error, app_commands.MissingPermissions):
        await interaction.response.send_message("No permission", ephemeral=True)
```

### Common Patterns in This Codebase

1. **Multi-Step Forms**: Data is passed between modals via View class constructors
2. **Error Handling**: Each slash command has a corresponding error handler
3. **Ephemeral Messages**: User-facing confirmations use `ephemeral=True`
4. **Embeds for Logs**: Rich embeds used for formatted logging

## Development Workflow

### Setting Up Development Environment

1. **Clone repository**:
   ```bash
   git clone <repo-url>
   cd Bot-Moley
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment**:
   ```bash
   # Create .env file
   echo "DISCORD_TOKEN=your_token" > .env
   ```

4. **Run bot**:
   ```bash
   python bot.py
   ```

### Testing Changes

1. **Test in development server first**: Never test directly in production
2. **Verify slash commands sync**: Check console output on startup
3. **Test permission errors**: Ensure non-admins get proper error messages
4. **Test form flow**: Complete entire multi-step form process
5. **Verify logging**: Check that embeds appear correctly in log channel

### Git Workflow

**Branch Naming**: Currently on `claude/claude-md-mit2fo3d8gubljfd-012CrnrrE64Vuc33DCw8grtp`

**Commit Messages**: Historical pattern shows simple descriptive commits:
- "Update bot.py" - for functionality changes
- "Add files via upload" - for new files
- "Delete [filename]" - for removals

**Best Practices**:
- Always test before committing
- Keep commits focused on single changes
- Update this CLAUDE.md when adding new features

## Common Tasks

### Adding a New Slash Command

1. Define command with `@bot.tree.command()`
2. Add parameter descriptions with `@app_commands.describe()`
3. Add permission check with `@app_commands.checks.has_permissions()`
4. Implement command function
5. Create error handler function with `@command.error` decorator
6. Restart bot to sync commands

### Modifying the Vehicle Form

**To add fields to Modal 1** (bot.py:24-42):
1. Add `TextInput` in `__init__` method
2. Access value in `on_submit` via `self.children[index].value`
3. Pass new value to `OpenVenteVehiculeModal2` constructor
4. Update Modal 2 constructor to accept new parameter

**To add fields to Modal 2** (bot.py:45-68):
1. Add `TextInput` in `__init__` method
2. Add corresponding embed field in `on_submit`
3. Access value via `self.children[index].value`

**Important**: Modal can have max 5 text inputs (Discord limitation)

### Changing the Log Channel

Modify `CHANNEL_ID` constant on line 22:
```python
CHANNEL_ID = 1234567890  # Replace with new channel ID
```

Get channel ID: Enable Developer Mode in Discord → Right-click channel → Copy ID

### Adding New Admin Commands

Follow pattern from existing commands (bot.py:91-143):
1. Use `@bot.tree.command()` for slash commands
2. Always add `@app_commands.checks.has_permissions(administrator=True)`
3. Implement error handler for `MissingPermissions`
4. Use `ephemeral=True` for confirmation messages

## Important Notes

### Discord API Limitations

1. **Modal Limits**:
   - Maximum 5 text inputs per modal
   - Text input max length: 4000 characters (short) or 1024 (paragraph)
   - Modals must be sent as response to interaction

2. **Interaction Timeouts**:
   - Must respond to interaction within 3 seconds
   - Use `interaction.response.defer()` for long operations
   - Follow-up messages use `interaction.followup.send()`

3. **Button Timeouts**:
   - Views have configurable timeout (currently 180 seconds)
   - Buttons become disabled after timeout
   - Cannot have persistent buttons without database persistence

### Security Considerations

1. **Token Security**: Never commit `.env` file to git
2. **Permission Checks**: All admin commands have permission decorators
3. **Input Validation**: Currently minimal - consider adding validation for:
   - Date format validation
   - License plate format
   - User mention validation

### Hosting Considerations

**Keep-Alive System**: The Flask server (keep_alive.py) is designed for free hosting platforms that:
- Put inactive apps to sleep
- Need periodic HTTP requests to stay awake
- Common on: Replit, Railway, Render free tier

**Not needed if**:
- Running on VPS/dedicated server
- Using proper hosting with 24/7 uptime
- Running locally for development

## Troubleshooting

### Bot Not Responding to Slash Commands
1. Check if commands synced successfully in console
2. Verify bot has `applications.commands` scope
3. Try force sync: manually call `await bot.tree.sync()` in `on_ready`
4. Check if bot is in the server

### Permission Errors
1. Verify bot role has administrator permission
2. Check role hierarchy (bot role must be high enough)
3. Ensure channel-specific permissions don't override

### Modal Not Appearing
1. Modals must be sent as `interaction.response`
2. Cannot send modal after already responding to interaction
3. Check for console errors

### Form Data Not Logging
1. Verify `CHANNEL_ID` is correct
2. Check bot has send message permission in log channel
3. Check bot has embed links permission

## Future Enhancement Ideas

### Potential Improvements
1. **Database Integration**: Store sales history for auditing
2. **Search Functionality**: Query past sales by vehicle, seller, or buyer
3. **Statistics Commands**: Show total sales, most active sellers, etc.
4. **Form Validation**: Validate date format, license plate format
5. **Confirmation System**: Require buyer confirmation before logging
6. **Receipt Generation**: Generate PDF receipts for sales
7. **Role-Based Access**: Different permissions for different form types
8. **Multilingual Support**: Add English language option
9. **Export Feature**: Export sales data to CSV/Excel

### Architectural Considerations
- Consider using `discord.ext.commands.Cog` to organize commands by category
- Implement database (SQLite/PostgreSQL) for data persistence
- Add logging framework (Python `logging` module) for better debugging
- Consider configuration file (JSON/YAML) instead of hardcoded constants

## Resources

### Documentation Links
- [discord.py Documentation](https://discordpy.readthedocs.io/)
- [Discord Developer Portal](https://discord.com/developers/docs)
- [discord.py Guide - Interactions](https://discordpy.readthedocs.io/en/stable/interactions/api.html)

### Related Files
- Bot Token: Stored in `.env` as `DISCORD_TOKEN`
- Log Channel: Channel ID `1347731990752788510` in bot.py:22

---

**Last Updated**: 2025-12-05
**Bot Version**: Based on discord.py 2.4.0
**Python Version**: 3.x (3.8+ recommended for discord.py)
