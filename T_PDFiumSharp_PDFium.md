# PDFium Class
 

Static class containing the native (imported) PDFium functions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;PDFiumSharp.PDFium<br />
**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static class PDFium
```

The PDFium type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_PDFiumSharp_PDFium_IsAvailable">IsAvailable</a></td><td>
Gets a value indicating whether the PDFium library is available. `false` is returned if the native libraries could not be loaded for some reason.</td></tr></table>&nbsp;
<a href="#pdfium-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_CloseDocument">FPDF_CloseDocument</a></td><td>
Close a loaded PDF document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_ClosePage">FPDF_ClosePage</a></td><td>
Close a loaded PDF page.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_CopyViewerPreferences">FPDF_CopyViewerPreferences</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_CountNamedDests">FPDF_CountNamedDests</a></td><td>
Get the count of named destinations in the PDF document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_CreateNewDocument">FPDF_CreateNewDocument</a></td><td>
Create a new PDF document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_DeviceToPage">FPDF_DeviceToPage</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_GetDocPermissions">FPDF_GetDocPermissions</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_GetFileVersion">FPDF_GetFileVersion</a></td><td>
Get the file version of the given PDF document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_GetLastError">FPDF_GetLastError</a></td><td>
Get last error code when a function fails.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_GetNamedDestByName">FPDF_GetNamedDestByName</a></td><td>
Get a the destination handle for the given name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_GetPageCount">FPDF_GetPageCount</a></td><td>
Get total number of pages in the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_GetPageHeight">FPDF_GetPageHeight</a></td><td>
Get page height.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_GetPageSizeByIndex">FPDF_GetPageSizeByIndex</a></td><td>
Get the size of the page at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_GetPageWidth">FPDF_GetPageWidth</a></td><td>
Get page width.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_GetSecurityHandlerRevision">FPDF_GetSecurityHandlerRevision</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_ImportPages">FPDF_ImportPages(FPDF_DOCUMENT, FPDF_DOCUMENT, Int32, Int32[])</a></td><td>
Imports pages from *src_doc* to *dest_doc*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_ImportPages_1">FPDF_ImportPages(FPDF_DOCUMENT, FPDF_DOCUMENT, String, Int32)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_InitLibrary">FPDF_InitLibrary</a></td><td>
Initialize the PDFium library</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_InitLibraryWithConfig">FPDF_InitLibraryWithConfig</a></td><td>
Initialize the PDFium library</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_LoadDocument">FPDF_LoadDocument(Byte[], String)</a></td><td>
Loads a PDF document from memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_LoadDocument_2">FPDF_LoadDocument(Stream, String)</a></td><td>
Loads a PDF document from a stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_LoadDocument_3">FPDF_LoadDocument(String, String)</a></td><td>
Open and load a PDF document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_LoadDocument_1">FPDF_LoadDocument(Stream, Int32, String)</a></td><td>
Loads a PDF document from '*length*' bytes read from a stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_LoadPage">FPDF_LoadPage</a></td><td>
Load a page inside the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_PageToDevice">FPDF_PageToDevice</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_RenderPageBitmap">FPDF_RenderPageBitmap</a></td><td>
Render contents of a page to a device independent bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_RenderPageBitmapWithMatrix">FPDF_RenderPageBitmapWithMatrix</a></td><td>
Render contents of a page to a device independent bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_SaveAsCopy">FPDF_SaveAsCopy</a></td><td>
Saves a PDF document to a stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_VIEWERREF_GetDuplex">FPDF_VIEWERREF_GetDuplex</a></td><td>
Returns the paper handling option to be used when printing from the print dialog.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_VIEWERREF_GetNumCopies">FPDF_VIEWERREF_GetNumCopies</a></td><td>
Returns the number of copies to be printed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_VIEWERREF_GetPrintPageRange">FPDF_VIEWERREF_GetPrintPageRange</a></td><td>
Page numbers to initialize print dialog box when file is printed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDF_VIEWERREF_GetPrintScaling">FPDF_VIEWERREF_GetPrintScaling</a></td><td>
Whether the PDF document prefers to be scaled or not.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFBitmap_Create">FPDFBitmap_Create</a></td><td>
Create a device independent bitmap (FXDIB).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFBitmap_CreateEx">FPDFBitmap_CreateEx</a></td><td>
Create a device independent bitmap (FXDIB).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFBitmap_Destroy">FPDFBitmap_Destroy</a></td><td>
Destroy a bitmap and release all related buffers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFBitmap_FillRect">FPDFBitmap_FillRect</a></td><td>
Fill a rectangle in a bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFBitmap_GetBuffer">FPDFBitmap_GetBuffer</a></td><td>
Get data buffer of a bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFBitmap_GetHeight">FPDFBitmap_GetHeight</a></td><td>
Get height of a bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFBitmap_GetStride">FPDFBitmap_GetStride</a></td><td>
Get number of bytes for each line in the bitmap buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFBitmap_GetWidth">FPDFBitmap_GetWidth</a></td><td>
Get width of a bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFPage_Delete">FPDFPage_Delete</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFPage_GetRotation">FPDFPage_GetRotation</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFPage_New">FPDFPage_New</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_PDFiumSharp_PDFium_FPDFPage_SetRotation">FPDFPage_SetRotation</a></td><td /></tr></table>&nbsp;
<a href="#pdfium-class">Back to Top</a>

## See Also


#### Reference
<a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />