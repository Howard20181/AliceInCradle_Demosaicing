# AliceInCradle_Demosaicing

## Modification Description (English)

Use `dnSpy` to decompile `\AliceInCradle_Data\Managed\Assembly-CSharp.dll`, and modify the `MosaicShower.FnDrawMosaic` method so that **no mosaic is drawn in non-sensitive mode (`is_sensitive == false`)**, while **preserving the normal obscuring functionality in sensitive mode (`is_sensitive == true`)**.

### Specific Changes

Locate the non‑sensitive branch (`if (!this.is_sensitive)`) inside `MosaicShower.FnDrawMosaic` and add `return true;` at its beginning to completely skip the entire mosaic drawing loop for non‑sensitive mode.

```csharp
// Before
if (!this.is_sensitive)
{
    // ... pixelated mosaic drawing logic ...
}

// After
if (!this.is_sensitive)
{
    return true;  // Draw nothing in non‑sensitive mode
    // ... the original pixelated mosaic logic is skipped ...
}
```

### Why This Approach?

- **Cleaner**: No mosaic is drawn at all in non‑sensitive mode, leaving the screen completely clear.
- **Compatible with sensitive mode**: The camera binding is retained (`use_mosaic` stays `true`), so when the game switches back to sensitive mode, the blur‑circle obscuring **takes effect immediately** without needing to rebind any data.
- **Better than modifying `setTarget`**: The old approach of forcing `num` to 0 would unregister the camera callback, preventing the mosaic from reappearing when re‑entering sensitive mode. The new method avoids that problem.

### Notes

- Before compiling, make sure to fix any ambiguous overload errors (e.g., CS0121). It is recommended to change `X.Mx(2, X.sensitive_level)` to `X.Mx((byte)2, X.sensitive_level)` to explicitly call the `byte` overload.
- Different game versions may have incompatible `Assembly-CSharp.dll` files; please re‑apply the modification for the corresponding version.
