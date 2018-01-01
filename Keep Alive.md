Extends the life of a session

**`URL`** : `{account}.nanorep.co/api/widget/v1/keepAlive.js`

**`Query Parameters`** : 
```
sid={sessionId}
```

**`Method`** : GET

**`Session required`** : YES

**`Sample URL`**: https://nanorep.nanorep.co/api/widget/v1/keepalive.js?Referer=app/com.nanorep.NanoDemoApp/iOS/14/app&sid= {[sessionId](Create-Session)}

## Success Responses

**`Code`** : 200 OK

**`Content`** : In this example, the user can extend the life of the session id.

```json
{}
```

# Embed PDF

[![Plugin Version](https://img.shields.io/wordpress/plugin/v/dirtysuds-embed-pdf.svg)](https://wordpress.org/plugins/dirtysuds-embed-pdf/)
[![License](https://img.shields.io/badge/license-GPLv2-blue.svg)](https://wordpress.org/about/license/)
[![Tested Version](https://img.shields.io/wordpress/v/dirtysuds-embed-pdf.svg)](https://wordpress.org/plugins/dirtysuds-embed-pdf/)
[![Rating](https://img.shields.io/wordpress/plugin/r/dirtysuds-embed-pdf.svg)](https://wordpress.org/support/view/plugin-reviews/dirtysuds-embed-pdf)
[![Downloads](https://img.shields.io/wordpress/plugin/dt/dirtysuds-embed-pdf.svg)](https://wordpress.org/plugins/dirtysuds-embed-pdf/)

**Adds pseudo oembed support for PDF documents**

Will embed a PDF file using Google Docs Viewer

Simply include the URL for a PDF document on it's own line, or wrapped in the embed tag like `[embed]http://www.axmag.com/download/pdfurl-guide.pdf[/embed]` and the plugin will embed the PDF into the page using the Google Docs Viewer embed code.

The url must end with `.pdf`