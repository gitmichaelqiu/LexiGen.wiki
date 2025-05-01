You need to update these files:

## models/config.py

```python
DEFAULT_CONFIG = {
    [New Prompt] = "[Default Value]",
}
```

## services/settings_service.py

Update

```python
class SettingsService:
    def __init__():
        self.[New Prompt] = [Default Value]

    def load_settings():
        if oa.path.exists():
            try:
                with open() as f:
                    for key, value in DEFAULT_CONFIG.items():
                        elif key == '[New Prompt]':
                            self.external_[New Prompt] = self.settings.get('[New Prompt]')
                            
                        if key not in self.settings or key in [[New Prompt]]

    def save_settings():
        self.[New Prompt] = self.external_[New Prompt]
```

## ui/components/sentence_widget.py

```python
class AnalysisWindow():
    def __init__():
        if r'{Placeholder}' not in api_service.settings_service.get_settings("[New Prompt]"):
            messagebox.showerror(
                get_translation(language, "error_title"),
                get_translation(language, "invalid_prompt_format")
            )
            return
```

## ui/components/settings_panel.py

```python
class SettingsPanel():
    def toggle_prompt():
        if self.using_custom_prompt:
            custom_[New Prompt] = settings_service.external_[New Prompt]

            if custom_[New Prompt]:
                settings_service.settings["[New Prompt]"] = custom_[New Prompt] if custom_[New Prompt] else DEFAULT_CONFIG["New Prompt"]

        else:
            settings_service.settings["[New Prompt]"] = DEFAULT_CONFIG["[New Prompt]"]
```