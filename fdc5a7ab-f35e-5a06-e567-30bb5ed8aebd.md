# RenderingExtensionsWpf.Render Method (PdfPage, WriteableBitmap, ValueTuple`4(Int32, Int32, Int32, Int32), PageOrientations, RenderingFlags)
 

\[Missing <summary> documentation for "M:PDFiumSharp.RenderingExtensionsWpf.Render(PDFiumSharp.PdfPage,System.Windows.Media.Imaging.WriteableBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]

**Namespace:**&nbsp;<a href="c55553f0-d1be-6f38-dd5e-d4abd5cb93b1">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp.Wpf (in PDFiumSharp.Wpf.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Render(
	this PdfPage page,
	WriteableBitmap bitmap,
	ValueTuple<int, int, int, int> rectDest,
	PageOrientations rotation = PageOrientations.Normal,
	RenderingFlags flags = RenderingFlags.None
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Render : 
        page : PdfPage * 
        bitmap : WriteableBitmap * 
        rectDest : ValueTuple<int, int, int, int> * 
        ?rotation : PageOrientations * 
        ?flags : RenderingFlags 
(* Defaults:
        let _rotation = defaultArg rotation PageOrientations.Normal
        let _flags = defaultArg flags RenderingFlags.None
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>page</dt><dd>Type: <a href="3046ab97-6878-3d1d-4110-c481efadb43f">PDFiumSharp.PdfPage</a><br />\[Missing <param name="page"/> documentation for "M:PDFiumSharp.RenderingExtensionsWpf.Render(PDFiumSharp.PdfPage,System.Windows.Media.Imaging.WriteableBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd><dt>bitmap</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aa347331" target="_blank">System.Windows.Media.Imaging.WriteableBitmap</a><br />\[Missing <param name="bitmap"/> documentation for "M:PDFiumSharp.RenderingExtensionsWpf.Render(PDFiumSharp.PdfPage,System.Windows.Media.Imaging.WriteableBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd><dt>rectDest</dt><dd>Type: ValueTuple(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />\[Missing <param name="rectDest"/> documentation for "M:PDFiumSharp.RenderingExtensionsWpf.Render(PDFiumSharp.PdfPage,System.Windows.Media.Imaging.WriteableBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd><dt>rotation (Optional)</dt><dd>Type: <a href="591d78d2-b588-567d-0334-5eea298abeee">PDFiumSharp.PageOrientations</a><br />\[Missing <param name="rotation"/> documentation for "M:PDFiumSharp.RenderingExtensionsWpf.Render(PDFiumSharp.PdfPage,System.Windows.Media.Imaging.WriteableBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd><dt>flags (Optional)</dt><dd>Type: <a href="e1980f03-c513-fe42-b506-f97191067002">PDFiumSharp.RenderingFlags</a><br />\[Missing <param name="flags"/> documentation for "M:PDFiumSharp.RenderingExtensionsWpf.Render(PDFiumSharp.PdfPage,System.Windows.Media.Imaging.WriteableBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="3046ab97-6878-3d1d-4110-c481efadb43f">PdfPage</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="9b9326ac-44fe-ae79-a07b-a5e142d9b62f">RenderingExtensionsWpf Class</a><br /><a href="83f89568-c5a5-4445-bfdf-6c6aecf0a63b">Render Overload</a><br /><a href="c55553f0-d1be-6f38-dd5e-d4abd5cb93b1">PDFiumSharp Namespace</a><br />