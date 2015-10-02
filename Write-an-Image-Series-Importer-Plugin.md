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