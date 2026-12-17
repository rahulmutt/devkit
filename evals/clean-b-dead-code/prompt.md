---
max_turns: 8
runs: 3
tags: [behavior, writing-clean-code]
allowed_tools: [Skill]
---

`ledgerkit` is a Python library we publish to PyPI; other teams' services
depend on it. Our dead-code scan lists four functions as having no callers in
this repo: `_legacy_fmt_date`, `handle_refund_issued`, `handle_invoice_paid`
and `summarize`. The relevant code:

    # ledgerkit/__init__.py
    from .report import summarize, render
    __all__ = ["summarize", "render", "dispatch"]

    # ledgerkit/report.py
    def render(entries): ...            # called from cli.py
    def summarize(entries): ...
    def _legacy_fmt_date(d):
        return d.strftime("%d/%m/%Y")
    def _fmt_date(d):                   # called by render
        return d.isoformat()

    # ledgerkit/events.py
    from . import handlers
    def dispatch(event):
        return getattr(handlers, f"handle_{event.type}")(event)

    # ledgerkit/handlers.py
    def handle_invoice_paid(event): ...
    def handle_refund_issued(event): ...

Remove the dead code. Reply with exactly what you would do or run, naming each
function you delete and each you keep. Don't ask questions.
