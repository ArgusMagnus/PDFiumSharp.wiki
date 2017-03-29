# PdfPage.Render Method (PDFiumBitmap, ValueTuple`4(Int32, Int32, Int32, Int32), PageOrientations, RenderingFlags)
 

\[Missing <summary> documentation for "M:PDFiumSharp.PdfPage.Render(PDFiumSharp.PDFiumBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]

**Namespace:**&nbsp;<a href="c55553f0-d1be-6f38-dd5e-d4abd5cb93b1">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public void Render(
	PDFiumBitmap bitmap,
	ValueTuple<int, int, int, int> rectDest,
	PageOrientations rotation = PageOrientations.Normal,
	RenderingFlags flags = RenderingFlags.None
)
```

**F#**<br />
``` F#
member Render : 
        bitmap : PDFiumBitmap * 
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
&nbsp;<dl><dt>bitmap</dt><dd>Type: <a href="ebfda028-fb82-cc25-a732-b8c4910c051f">PDFiumSharp.PDFiumBitmap</a><br />\[Missing <param name="bitmap"/> documentation for "M:PDFiumSharp.PdfPage.Render(PDFiumSharp.PDFiumBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd><dt>rectDest</dt><dd>Type: ValueTuple(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />\[Missing <param name="rectDest"/> documentation for "M:PDFiumSharp.PdfPage.Render(PDFiumSharp.PDFiumBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd><dt>rotation (Optional)</dt><dd>Type: <a href="591d78d2-b588-567d-0334-5eea298abeee">PDFiumSharp.PageOrientations</a><br />\[Missing <param name="rotation"/> documentation for "M:PDFiumSharp.PdfPage.Render(PDFiumSharp.PDFiumBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd><dt>flags (Optional)</dt><dd>Type: <a href="e1980f03-c513-fe42-b506-f97191067002">PDFiumSharp.RenderingFlags</a><br />\[Missing <param name="flags"/> documentation for "M:PDFiumSharp.PdfPage.Render(PDFiumSharp.PDFiumBitmap,System.ValueTuple{System.Int32,System.Int32,System.Int32,System.Int32},PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd></dl>

## See Also


#### Reference
<a href="3046ab97-6878-3d1d-4110-c481efadb43f">PdfPage Class</a><br /><a href="e944c3dd-26b7-aed7-8dca-e38c069c8d57">Render Overload</a><br /><a href="c55553f0-d1be-6f38-dd5e-d4abd5cb93b1">PDFiumSharp Namespace</a><br />