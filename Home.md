Welcome to the utat_payload wiki!

Todo:

Need to remove manual triggering of camera. Find way to automatically get video. In long run, want full GigE functionality.
Try out:

    arv_device_set_float_feature_value (arv_camera_get_device (camera), 
    "AcquisitionFrameRateAbs", arv_option_frequency);

Helpful links:

* [aravis mailing list for framerate support](http://comments.gmane.org/gmane.comp.video.aravis/506)
* [genicam introduction](http://cdn.metricmarketing.ca/www.machinevision.ca/files/Support_Documents_and_Downloads/AF00005601_GenICam_-_The_New_Programming_Interface_Standard_for_Cameras_-_White_Paper.pdf?this=that)
