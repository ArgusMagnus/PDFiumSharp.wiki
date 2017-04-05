# PDFiumBitmap Class
 

A bitmap to which a <a href="T_PDFiumSharp_PdfPage">PdfPage</a> can be rendered.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_PDFiumSharp_Types_NativeWrapper_1">PDFiumSharp.Types.NativeWrapper</a>(<a href="T_PDFiumSharp_Types_FPDF_BITMAP">FPDF_BITMAP</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;PDFiumSharp.PDFiumBitmap<br />
**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public sealed class PDFiumBitmap : NativeWrapper<FPDF_BITMAP>
```

The PDFiumBitmap type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PDFiumBitmap__ctor_1">PDFiumBitmap(Int32, Int32, Boolean)</a></td><td>
Creates a new PDFiumBitmap. Unmanaged memory is allocated which must be freed by calling Dispose(FPDF_BITMAP).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PDFiumBitmap__ctor">PDFiumBitmap(Int32, Int32, BitmapFormats, IntPtr, Int32)</a></td><td>
Creates a new PDFiumBitmap using memory allocated by the caller. The caller is responsible for freeing the memory and that the adress stays valid during the lifetime of the returned PDFiumBitmap.</td></tr></table>&nbsp;
<a href="#pdfiumbitmap-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PDFiumBitmap_BytesPerPixel">BytesPerPixel</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PDFiumBitmap_Format">Format</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_Types_NativeWrapper_1_Handle">Handle</a></td><td>
Handle which can be used with the native <a href="T_PDFiumSharp_PDFium">PDFium</a> functions.
 (Inherited from <a href="T_PDFiumSharp_Types_NativeWrapper_1">NativeWrapper(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PDFiumBitmap_Height">Height</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_Types_NativeWrapper_1_IsDisposed">IsDisposed</a></td><td>
Gets a value indicating whether <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a> was already called on this instance.
 (Inherited from <a href="T_PDFiumSharp_Types_NativeWrapper_1">NativeWrapper(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PDFiumBitmap_Scan0">Scan0</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PDFiumBitmap_Stride">Stride</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PDFiumBitmap_Width">Width</a></td><td /></tr></table>&nbsp;
<a href="#pdfiumbitmap-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PDFiumBitmap_AsBmpStream">AsBmpStream</a></td><td>
Exposes the underlying image data directly as read-only stream in the <a href="https://en.wikipedia.org/wiki/BMP_file_format" target="_blank">BMP</a> file format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PDFiumBitmap_Fill">Fill</a></td><td>
Fills the whole PDFiumBitmap with *color*. The pixel values in the rectangle are replaced and not blended.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PDFiumBitmap_FillRectangle">FillRectangle</a></td><td>
Fills a rectangle in the PDFiumBitmap with *color*. The pixel values in the rectangle are replaced and not blended.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PDFiumBitmap_Save">Save(Stream, Double, Double)</a></td><td>
Saves the PDFiumBitmap in the <a href="https://en.wikipedia.org/wiki/BMP_file_format" target="_blank">BMP</a> file format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PDFiumBitmap_Save_1">Save(String, Double, Double)</a></td><td>
Saves the PDFiumBitmap in the <a href="https://en.wikipedia.org/wiki/BMP_file_format" target="_blank">BMP</a> file format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#pdfiumbitmap-class">Back to Top</a>

## See Also


#### Reference
<a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />