# RenderingExtensionsGdiPlus.Render Method (PdfPage, Bitmap, ValueTuple`4(Int32, Int32, Int32, Int32), PageOrientations, RenderingFlags)
 

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp.GdiPlus (in PDFiumSharp.GdiPlus.dll) Version: 0.1.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Render(
	this PdfPage page,
	Bitmap renderTarget,
	ValueTuple<int, int, int, int> rectDest,
	PageOrientations orientation = PageOrientations.Normal,
	RenderingFlags flags = RenderingFlags.None
)
```


#### Parameters
&nbsp;<dl><dt>page</dt><dd>Type: <a href="T_PDFiumSharp_PdfPage">PDFiumSharp.PdfPage</a><br /></dd><dt>renderTarget</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">System.Drawing.Bitmap</a><br /></dd><dt>rectDest</dt><dd>Type: ValueTuple(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br /></dd><dt>orientation (Optional)</dt><dd>Type: <a href="T_PDFiumSharp_PageOrientations">PDFiumSharp.PageOrientations</a><br /></dd><dt>flags (Optional)</dt><dd>Type: <a href="T_PDFiumSharp_RenderingFlags">PDFiumSharp.RenderingFlags</a><br /></dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_PDFiumSharp_PdfPage">PdfPage</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_PDFiumSharp_RenderingExtensionsGdiPlus">RenderingExtensionsGdiPlus Class</a><br /><a href="Overload_PDFiumSharp_RenderingExtensionsGdiPlus_Render">Render Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />