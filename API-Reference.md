This section documents the main modules and functions in **Incoming-BG**.

## Core Modules

- **IncCallout-BG.lua**: Core battleground logic and notifications.
- **IncCallout-Cata.lua**: Cataclysm battleground support and features.
- **IncCallout-Classic.lua**: Classic battleground support.
- **IncCallout-Mists.lua**: Mists of Pandaria battleground support.
- **cooldowns.lua**: Manages cooldown timers and related logic.
- **map.lua**: Handles battleground map data and location processing.

## Key Functions

- Each module contains battleground-specific logic for detecting events and sending chat messages.
- The Options UI is integrated to allow users to toggle features and adjust settings in-game.
- All notifications are handled as chat messages, with no sound or external alerts.

> _As the project grows, update this reference with new modules and exported functions._