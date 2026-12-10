# Fixtures (synthetic only)

`router_features.npz`: X [1966, 16] float64, y [1966] int (0 hr, 1 it, 2 payments, 3 finance), groups [1966] int (template id).
A seeded stand-in for the Acme router's message features: 120 "templates" scattered around four team centres, 8-22 near-duplicate
rows per template (noise sd 0.15), plus 5 % exact copies; features 0-3 rescaled (x * 40 + 200) so standardising matters.
No real messages, people or companies. Regenerate: `PYTHONPATH=solution python fixtures/make_fixture.py` (seed 5022).
