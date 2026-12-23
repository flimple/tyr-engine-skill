## 10. Conventions for this engine

- C++20, engine style: small focused functions, no exceptions across the script boundary (the SDK handles it).
- Keep scripts in `Assets/Scripts/` (or next to the content they drive). One class per file is easiest to find.
- Name entities meaningfully; the hierarchy is how designers navigate the world.
- Report what you could not do. Missing engine features (§ top) are roadmap items, not things to fake.
