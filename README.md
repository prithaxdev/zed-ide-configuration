# Zed IDE Configuration

This repository contains the custom configuration for the Zed IDE, geared towards enhancing the development experience with tailored settings.

## Configuration Details

The configuration is stored in `~/.config/zed/settings.json`. Below are the key features:

### Agent Settings

- **Default Model**: Uses the model `claude-sonnet-4-6` with high effort.
- **Thinking Enablement**: Enabled to enhance the AI's capability during coding tasks.

### UI Customization

- **Theme**: Applied **Aura Dark** theme.
- **Icon Theme**: Set to **Warm Charmed Icons**.

#### Theme Overrides

- Customized background and border colors for various elements to improve visibility and aesthetics.

### Terminal Settings

- **Font Family**: Uses **Dank Mono**.
- **Font Size**: Set to **14**.
- **Cursor Shape**: Configured to **underline**.

### Panels and Toolbars

- **Project Panel**: Docked on the right, with options to hide root and show git status.
- **Outline Panel**: Configured for a default width with adjustments for indentation guides.
- **Tab Bar**: Hidden from view to minimize distraction.
- **Toolbar**: Quick actions are disabled for a cleaner interface.

### Editor Features

- **Multi-Cursor Modifier**: Set to `cmd_or_ctrl`.
- **Prettier Support**: Enabled for code formatting.
- **Soft Wrap**: Configured to wrap according to editor width for better readability.

### Language Specific Settings

- **TypeScript**: Always treats brackets as autoclosed for smoother development.

## How to Use

1. Clone this repository or copy the `settings.json` file to `~/.config/zed/`.
2. Restart Zed IDE to apply the configuration.
