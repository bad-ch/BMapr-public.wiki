## wms_onlineresource / wfs_onlineresource

<sub>Version 0.9.21 and later</sup>  
<sup>Code: [HostService.cs](https://github.com/bad-ch/BMapr-public/blob/master/BMapr.GDAL.WebApi/Services/HostService.cs)</sup>  

`wms_onlineresource` or `wfs_onlineresource` is set in the map’s web object metadata and specifies the URL that should be used to access your server. This is required for the GetCapabilities output. See also [Setup a Mapfile For Your WMS](https://mapserver.org/ogc/wms_server.html#setup-a-mapfile-for-your-wms)

With BMapr, `wms_onlineresource` or `wfs_onlineresource` can be set with variables. e.g.:
```
MAP
...
  WEB
    METADATA
      "wfs_onlineresource" "#host#/api/Ogc/#project#?"
      ...
    END
  END
...
END #map 
```

`#host#` can be set by three different ways:
1. In [appsettings.json](BMapr.GDAL.WebApi/appsettings.json)
2. in the request header. Set `X-Forwarded-Proto` to `http` or `https` and `X-Forwarded-Host` (`myhost.com`)
3. if 1 and 2 are empty values, `Host` and `Scheme` from the request header will be used.