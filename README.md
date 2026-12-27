# Portfolio (first version)

**This is my old portfolio. The current one is [Portfolio-Sayem](https://github.com/Athaher-Sayem/Portfolio-Sayem).**

Built with Flask and Bootstrap 5. To run it:

```bash
pip install -r requirements.txt
python app.py
```

## How it fits together

```mermaid
flowchart LR
    B[Browser] --> F[app.py: Flask, holds the content]
    F --> T[templates/index.html]
    T --> B
    F --> C[CV as PDF]
```

## Licence

[MIT](LICENSE).
