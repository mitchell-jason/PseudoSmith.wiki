(`RECORD`, `CURRENCY`, `LOCALIZE`) map to native, version-aware C#.

```text
/*
 ============================================================
 TARGET_LANGUAGE         : C#
 TARGET_PLATFORM         : linux
 TARGET_LANGUAGE_VERSION : C# 12 / .NET 8
 NAMING_CONVENTIONS      : PascalCase
 ============================================================
*/

MODULE "Pricing"

    RECORD LineItem { Name: STRING, Quantity: INT, UnitPrice: CURRENCY }

    FUNCTION FormatTotal(items)
    START
        Sum Quantity * UnitPrice across all items.
        Keep the money exact — use decimal, never double.
        LOCALIZE the total as a currency string for the "en-GB" culture and return it.
    END

END MODULE
```

```csharp
using System.Globalization;

namespace Pricing;

// RECORD -> native record (C# 9+); CURRENCY -> decimal, never double. Value equality is built in.
public record LineItem(string Name, int Quantity, decimal UnitPrice);

public static class PricingCalculator
{
    public static string FormatTotal(IEnumerable<LineItem> items)
    {
        // Exact decimal math for money — no floating point.
        decimal total = items.Sum(i => i.Quantity * i.UnitPrice);

        // LOCALIZE -> CultureInfo currency formatting.
        return total.ToString("C", CultureInfo.GetCultureInfo("en-GB"));
    }
}
```

What the translator inferred without pausing: the `Sum` over the items, `decimal` for exact money,
and `CultureInfo` for `LOCALIZE`. What it would report: `RECORD` requires C# 9+ (satisfied by the
declared C# 12 target).

---

## 6. What makes C# pause (Step 3.3)

- **Target framework/version unclear** when it changes available syntax (`record`, `required`,
  file-scoped namespaces) or APIs (.NET Framework vs modern .NET).
- **GUI anchors with no `TARGET_UI_FRAMEWORK`** (one of WinForms/WPF/MAUI/Avalonia), or a
  **framework that doesn't match `TARGET_PLATFORM`** (WinForms/WPF on Linux/macOS; Avalonia is the
  Linux choice, MAUI for macOS/Android).
- **Database intent with no `DATABASE_PROVIDER`**, or a provider that needs a package
  (`Npgsql`, `Microsoft.Data.Sqlite`…) with no `DATABASE_DRIVER`. No EF/Dapper unless
  declared.
- **Security mechanism unspecified or unavailable** — e.g. `bcrypt` (needs a declared package),
  encryption with no algorithm/key policy, token signing.
- **A capability needs a NuGet package** that isn't declared and has no BCL equivalent.
- **Win32 / native interop** requested on a non-Windows target.

---