# RenderingExtensionsGdiPlus.Render Method (PdfPage, Bitmap, PageOrientations, RenderingFlags)
 

Renders the page to a <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp.GdiPlus (in PDFiumSharp.GdiPlus.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Render(
	this PdfPage page,
	Bitmap bitmap,
	PageOrientations orientation = PageOrientations.Normal,
	RenderingFlags flags = RenderingFlags.None
)
```


#### Parameters
&nbsp;<dl><dt>page</dt><dd>Type: <a href="T_PDFiumSharp_PdfPage">PDFiumSharp.PdfPage</a><br />The page which is to be rendered.</dd><dt>bitmap</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">System.Drawing.Bitmap</a><br />\[Missing <param name="bitmap"/> documentation for "M:PDFiumSharp.RenderingExtensionsGdiPlus.Render(PDFiumSharp.PdfPage,System.Drawing.Bitmap,PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd><dt>orientation (Optional)</dt><dd>Type: <a href="T_PDFiumSharp_PageOrientations">PDFiumSharp.PageOrientations</a><br />The orientation at which the page is to be rendered.</dd><dt>flags (Optional)</dt><dd>Type: <a href="T_PDFiumSharp_RenderingFlags">PDFiumSharp.RenderingFlags</a><br />The flags specifying how the page is to be rendered.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_PDFiumSharp_PdfPage">PdfPage</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_PDFiumSharp_RenderingExtensionsGdiPlus">RenderingExtensionsGdiPlus Class</a><br /><a href="Overload_PDFiumSharp_RenderingExtensionsGdiPlus_Render">Render Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />