This page explains how to write an image series importer plugin. It basically explains the plugin **qtimagerimporters**, which is part of QuickFit. So you find the complete sourcecode in that plugin.

An image series importer plugin has to be derived from the ```QFPluginImporters```, whcih can also be used to implement other importers, such as for TCSPC data.  This base-class specifies two virtual main-function (in addition to the basic plugin-function) that you will ahve to implement: ```virtual QStringList getIDs() const;``` and ```virtual QFImporter* createImporter(QString id) const;``` the first one returns a list of the available readers in this plugin and the second one serves as a factory method for the readers.

Each reader, in turn, has to be derived from the class ```QFImporterImageSeries``` which specifies the interface for image readers (defined in ```/lib/qfimporterimageseries.h```). As all importers, this is a child-class of the basic interface ```QFImporter```.

# Setup of the Plugin
1. execute the shell script ```doc/plugin_template_projects/QFImporter/instance.sh```. It will generate a basic template for our importer plugin.
2. The script will ask you four parameters:
    * a class-name for the plugin. Use ```QFQtImageImporter```
    * an ID for the plugin. Use ```importers_qtimages```
    * a class-name for the first importer class. Use ```QFQtImageImporterPNG```, as it will import PNG files
    * an ID for the first importer class. Use ```importer_qt_png_qtimages```
3. Now you have a new subfolder ```qfqtimageimporter``` in ```doc/plugin_template_projects/QFImporter/instance.sh```, which you can copy into the plugins su-folder of QuickFit. 
4. Now you'll have to register this plugin in the QuickFit main project. If you are a QuickFit main developer, you can register the new plugin directly in ```quickfit3.pro``` by adding these lines to the file:

        SUBDIRS += plg_qfqtimageimporter
        plg_qfqtimageimporter.subdir=./plugins/qfqtimageimporter
        plg_qfqtimageimporter.depends = lib libqf3widgets

    If you are not a main developer, you can alternatively add these lines to the file ```userplugins.inc``` (create it if it does not exist yet and it will be evaluated automatically by ```quickfit3.pro```!)

The plugin consists of five files in the plugin-main directory:
* ```qfqtimageimporter.pro``` is the plugin project file for qmake
* ```qfqtimageimporter.h/cpp``` implements the main class of the plugin
* ```qfqtimageimporterpng.h/cpp``` implements the reader for PNG files

In addition there are two help files in the ```help```-subdirectory of the plugin-directory:
* ```importers_qtimages.html```documents the plugin (note that this file has the same name as the plugin-ID, otherwise it won't be found by QuickFit's Online-Help system.
* ```importer_qt_png.html```documents the PNG-importer (note that this file has the same name as the importer-ID, otherwise it won't be found by QuickFit's Online-Help system.

# Edit the basic plugin properties
Now open the file ```qfqtimageimporter.h``` and set the basic plugin metadata as follows:

            /** \brief name for the plugin */
            virtual QString getName() const { return tr("Image Importer Plugin for Qt Image readers"); }
    
            /** \brief short description for the plugin */
            virtual QString getDescription() const { return getName(); }
    
            /** \brief author the plugin */
            virtual QString getAuthor() const { return QString("Jan W. Krieger"); }
    
            /** \brief copyright information the plugin */
            virtual QString getCopyright() const { return tr("(c) 2015 by Jan W. Krieger"); }
    
            /** \brief weblink for the plugin */
            virtual QString getWeblink() const { return tr("http://www.dkfz.de/Macromol/quickfit/"); }
    
            /** \copydoc QFPlugin::getID()  */
            virtual QString getID() const { return "importers_qtimages"; }
    
            /** \copydoc QFPlugin::getIconFilename()  */
            virtual QString getIconFilename() const { return ":/lib/importer_icon.png"; }

Here you can provide the plugin author, names, icons etc. Note the function ```getID()``` which returns the plugin-id, as provided to the bash-script in the last step! The plugin will be identified by QuickFit under this name, which has to be unique. So possible add a pre- or postfix specifying you institutio to ensure this!

# Edit the reader factory methods
The instance.sh script has already implemented a basic version of the two factory classes for the image-reader plugin:

        QStringList QFQtImageImporter::getIDs() const {
            QStringList res;
            res<<"importer_qt_png";
            return res;
        }
        
        QFImporter* QFQtImageImporter::createImporter(QString id) const  {
            if (id=="importer_qt_png") {
                return new QFQtImageImporterPNG();
            } 
            return NULL;
        }

The first class returns a list of all available image readers in this plugin and the second one creates instances of the reader-classes. In teh form above, only one reader is available, anmely ``ìmporter_qt_png``` for PNG-files. Therefore the function ```createImporter()``` also only creates one type of importer classes. If you implement more image formats (see the full version of the pligin in the GIT-repostory), these have to be simply added to these two functions.

# Writing the QFImporterImageSeries implementation for PNG-files
Now we edit the files ``````. First you will have to ensure that the class `````` for our reader is derived from ```QFImporterImageSeries```. then you'll have to add all the virtual functions from this base-class to the new class. The class definition should then look as follows:

       class QFQtImageImporterPNG: public QFImporterImageSeries {
            public:
                QFQtImageImporterPNG();
                virtual ~QFQtImageImporterPNG();
                /*! \copydoc QFFitFunction::filter()   */
                virtual QString filter() const ;
                /*! \copydoc QFFitFunction::formatName()   */
                virtual QString formatName() const ;
                
                /** \brief open the given image sequence file
                 *  \param filename name of the image sequence file
                 *  \return \c true on success
                 */
                virtual bool open(QString filename);
                /** \brief close the currently opened image file */
                virtual void close();
                /** \brief return the number of frames in the files.
                 *
                 *  This does not change the state of the class. This method may have a long runtime, if it has to really count the frames!
                 */
                virtual uint32_t countFrames();
                /** \brief move the reading pointer back to the first frame */
                virtual void reset();
                /** \brief move on to the next frame in the file. return \c false if no further image exists */
                virtual bool nextFrame();
                
            protected:
                /** \brief return the width of the frames (valid after open() returned \c true */
                virtual uint32_t intFrameWidth();
                /** \brief return the height of the frames (valid after open() returned \c true */
                virtual uint32_t intFrameHeight();
                /** \brief return the number of channels in a frame (valid after open() returned \c true
                 *
                 *  \note The dfeault implementation of this function returns 1!
                 */
                virtual uint32_t intFrameChannels();
                /** \brief read a new frame into the given array of floating point numbers */
                virtual bool intReadFrameFloat(float* data, int channel=0);
                /** \brief read a new frame into the given array of floating point numbers */
                virtual bool intReadFrameDouble(double* data, int channel=0);
                /** \brief read a new frame into the given array of integers */
                virtual bool intReadFrameUINT16(uint16_t* data, int channel=0);
                
                /** \brief this QPixmap is used to represent the image-file */
                QImage img;
                /** \brief \c true, if this is a greyscale image */
                bool allGrey;
        };

The functions ```formatName()``` and ```filter()``` specify the name (e.g. "```PNG-files [Qt]```") and a file-name filter string (e.g. ```"PNG-files [Qt] (*.png)"```) for our new file-format.

The methods ```open()```,  ```close()```,  ```reset()``` are sue to open and close the image file and to return to the start of the file, i.e. the first frame (if available). the method ```nextFrame()``` navigates to the next frame (if available). Finally ```countFrames()``` returns the number of frames in the file (here 1). The implementation of these functions is very simple:

        bool QFQtImageImporterPNG::open(QString filename)
        {
            // load the frame from the file into the internal datastore
            if (img.load(filename, "PNG")) {
                allGrey=img.allGray(); // check for greyscale
                return !img.isNull();
            } else {
                return false;
            }
        }
        
        void QFQtImageImporterPNG::close()
        {
            // reset internal image to a NULL-image
            img=QImage();
        }
        
        uint32_t QFQtImageImporterPNG::countFrames()
        {
            return 1; // there is only one frame per PNG-file
        }
        
        void QFQtImageImporterPNG::reset()
        {
            // there is only one frame, so we have to do nothing
        }
        
        bool QFQtImageImporterPNG::nextFrame()
        {
            // only one frame, so there is no next frame!
            return false;
        }


The remainder of the functions return the frame-size and number of channels:


        uint32_t QFQtImageImporterPNG::intFrameWidth()
        {
            return img.width();
        }
        
        uint32_t QFQtImageImporterPNG::intFrameHeight()
        {
            return img.height();
        }
        
        uint32_t QFQtImageImporterPNG::intFrameChannels()
        {
            if (allGrey) return 1;
            else return 3;
        }


and read the contents of the frame(s):


        bool QFQtImageImporterPNG::intReadFrameFloat(float *data, int channel)
        {
            // all images will be 8-bit images. therefore we only implement intReadFrameUINT16() and use it here
            uint16_t* d=(uint16_t*)qfMalloc(img.width()*img.height()*sizeof(uint16_t));
            bool ok=intReadFrameUINT16(d, channel);
            if (ok) for (int i=0; i<img.width()*img.height(); i++) data[i]=d[i];
            qfFree(d);
            return ok;
        }
        
        bool QFQtImageImporterPNG::intReadFrameDouble(double *data, int channel)
        {
            // all images will be 8-bit images. therefore we only implement intReadFrameUINT16() and use it here
            uint16_t* d=(uint16_t*)qfMalloc(img.width()*img.height()*sizeof(uint16_t));
            bool ok=intReadFrameUINT16(d, channel);
            if (ok) for (int i=0; i<img.width()*img.height(); i++) data[i]=d[i];
            qfFree(d);
            return ok;
        }
        
        bool QFQtImageImporterPNG::intReadFrameUINT16(uint16_t *data, int channel)
        {
            if (allGrey) {
                for (int y=0; y<img.height(); y++) {
                    for (int x=0; x<img.width(); x++) {
                        data[y*img.width()+x]= qGray(img.pixel(x,y));
                    }
                }
                return true;
            } else if (channel==0){
                for (int y=0; y<img.height(); y++) {
                    for (int x=0; x<img.width(); x++) {
                        data[y*img.width()+x]= qRed(img.pixel(x,y));
                    }
                }
                return true;
            } else if (channel==1){
                for (int y=0; y<img.height(); y++) {
                    for (int x=0; x<img.width(); x++) {
                        data[y*img.width()+x]= qGreen(img.pixel(x,y));
                    }
                }
                return true;
            } else if (channel==2){
                for (int y=0; y<img.height(); y++) {
                    for (int x=0; x<img.width(); x++) {
                        data[y*img.width()+x]= qBlue(img.pixel(x,y));
                    }
                }
                return true;
            }
            return false;
        }

Internally QuickFit represents most images as double-arrays for each channel. However, some plugins may read another dataformat and QuickFt provides three of them in the readers: double, float and uint16_t. As we can savely assume that all images read from a Qt Image reader are 8-bit images (possibly with 3 color-channels), we only implement the method ```intReadFrameDouble(double *data, int channel)```, which reads the specified channel from the current frame into the given data array ```data```. This function first checks whether we have a greyscale image, or an RGB-image and reads the channels accordingly. The methods that read float and double-images then use this function internally by creting a temportaty uint16_t image and then casting&copying the results to their output-array (see above!). 