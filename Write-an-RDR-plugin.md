This tutorial describes how to write qn RDR plugin for QuickFit. The plugin will simply load a set of curves (X-Y-YError data) from one or more CSV files.

The result of this tutorial is the plugin in `plugins/qfrdrcurve/`

## Create plugin backbone
1. run the bash script `doc/plugin_template_projects/QFRawDataRecord/instance.sh`
      1. class name `QFRDRCurve`
      2. plugin id: `curves` 
      3. Now the script generates a subfolder `qfrdrcurve` with the plugin project files Initially three classes are created `QFRDRCurvePlugin` in 'qfrdrcurve.h/cpp' which represents the plugin and serves as a factory-class for the actual RDR-objects. The class `QFRDRCurveData` in `qfrdrcurve_data.h/cpp` represents an RDR object class. Finally `QFRDRCurveDataEditor` in `qfrdrcurve_dataeditor.h/cpp`  represents an editor widget, which displays the data in the RDR-editor. The file `qfrdrcurve.pro` is the qmake-project for this plugin and `qfrdrcurve.qrc` contains the resources (e.g. icons from the sub-folder `images`). The sub-folder `help` finally contains the online-help for this plugin, with the main help in `help/curves.html` and a tutorial in `help/tutorial.html`, which is registered in `help/tutorial..ini`.
2. copy the folder `qfrdrcurve` into the plugins folder of the Git-repository and add the following lines to `quickfit3.pro`:

>     SUBDIRS += plg_qfrdrcurve
>     plg_qfrdrcurve.subdir=./plugins/qfrdrcurve
>     plg_qfrdrcurve.depends = lib libqf3widgets


## Editing the plugin source-code in `qfrdrcurve.h/pp`

Now edit the file `qfrdrcurve.h`, which contains the main plugin and add the plugin metadata:

>     ......
>     virtual QString getID() const  { return tr("curves"); };
>     virtual QString getName() const  { return tr("XY-Curves-RDR"); };
>     virtual QString getDescription() const  { return tr("This RDR representy XY-curve data"); };
>     virtual QString getAuthor() const  { return tr("Jan W. Krieger"); };
>     virtual QString getCopyright() const  { return tr("(c) 2015 by Jan W. Krieger"); };
>     virtual QString getWeblink() const  { return tr("http://www.dkfz.de/Macromol"); };
>     ......

The file `qfrdrcurve.cpp` is already preset to perform its basic function (in addition to providing the plugin metadata):

### RDR Object Factory Method
The following method is a factory method that generates a new RDR object of tzype `QFRDRCurveData` for a specified project. It is called internally by QuickFit!
>     QFRawDataRecord* QFRDRCurvePlugin::createRecord(QFProject* parent) {
>         // factory method: create a QFRawDataRecord objectof the type of this plugin (QFRDRCurveData)
>         return new QFRDRCurveData(parent);
>     }

### RDR Menu Entry:
The following function registers an action into the 'Insert Raw Data Record' submenu that inserts one of our curve RDRs:

>     void QFRDRCurvePlugin::registerToMenu(QMenu* menu) {
>         // create a sub-menu
>         QMenu* m=menu->addMenu(tr("XY-Curves"));
>         // create menu entries to insert data with this type
>         QAction* action=new QAction(QIcon(getIconFilename()), tr("Insert single-file curves"), parentWidget);
>         action->setStatusTip(tr("Insert a new record, which represents one curve from one file"));
>         connect(action, SIGNAL(triggered()), this, SLOT(insertRecord()));
>         m->addAction(action);
>         action=new QAction(QIcon(getIconFilename()), tr("Insert multi-file curves"), parentWidget);
>         action->setStatusTip(tr("Insert a new record, which represents several curves form several files in one RDR"));
>         connect(action, SIGNAL(triggered()), this, SLOT(insertMultiFileRecord()));
>         m->addAction(action);
>     }

The actual insertionof the curve RDRs is done in `QFRDRCurvePlugin::insertRecord()`:
>      void QFRDRCurvePlugin::insertRecord(bool multi_file) {
>            if (project) {
>                // file formats to import
>                QStringList fileformats;
>                fileformats<<tr("CSV Files (*.dat *.txt *.csv)");
>                QString current_format_name=fileformats[0] ;
>                // let the user select some files to import
>                QStringList files = qfGetOpenFileNamesSet("curves/", parentWidget,
>                                      tr("Select Data File(s) to Import ..."),
>                                      settings->getCurrentRawDataDir(),
>                                      fileformats.join(";;"), &current_format_name);
>                if (files.size()>0) { // if the user selected files
>                    // here we store some initial parameters
>                    QMap<QString, QVariant> initParams;
>                    // add all properties in initParams that will be readonly
>                    QStringList paramsReadonly;
>                    paramsReadonly<<"FILETYPE";
>                    int fomratID=fileformats.indexOf(current_format_name);
>                    // For CSV-files we ask the user to specify the file parameters:
>                    if (fomratID==0) {
>                        QFDlgCSVParameters* csvDlg=new QFDlgCSVParameters(NULL, ProgramOptions::getConfigValue("curves/column_separator_save", ",").toString(),
>                                                                          ProgramOptions::getConfigValue("curves/decimal_separator_save", ".").toString(),
>                                                                          ProgramOptions::getConfigValue("curves/comment_start_save", "#").toString(),
>                                                                          ProgramOptions::getConfigValue("curves/header_start_save", "#!").toString());
>                        csvDlg->addColSelComboBox(tr("x-data column:"));
>                        csvDlg->addColSelComboBox(tr("y-data column:"));
>                        csvDlg->addColSelComboBox(tr("y-error column:"));
>                        csvDlg->setFileContents(files.value(0));
>                        if (csvDlg->exec()==QDialog::Accepted) {
>                            // set whatever you want (FILETYPE is just an example)!
>                            initParams["FILETYPE"]="CSV";
>                            ProgramOptions::setConfigValue("curves/column_separator_save", QString(csvDlg->get_column_separator()));
>                            ProgramOptions::setConfigValue("curves/decimal_separator_save", QString(csvDlg->get_decimal_separator()));
>                            ProgramOptions::setConfigValue("curves/comment_start_save", QString(csvDlg->get_comment_start()));
>                            ProgramOptions::setConfigValue("curves/header_start_save", QString(csvDlg->get_header_start()));
>                            // here we save the configuration as parameters in the new RDR, which we can sue later to interpret the CSV-file
>                            initParams["csv_column_separator"]=QString(csvDlg->get_column_separator());
>                            initParams["decimal_separator"]=QString(csvDlg->get_decimal_separator());
>                            initParams["comment_start"]=QString(csvDlg->get_comment_start());
>                            initParams["header_start"]=QString(csvDlg->get_header_start());
>                            initParams["column_x"]=csvDlg->getColSelComboBoxCurrentIndex(0);
>                            initParams["column_y"]=csvDlg->getColSelComboBoxCurrentIndex(1);
>                            initParams["column_yerr"]=csvDlg->getColSelComboBoxCurrentIndex(2);
>                            paramsReadonly<<"csv_column_separator"<<"decimal_separator"<<"comment_start"<<"header_start"<<"column_x"<<"column_y"<<"column_yerr";
>                        } else {
>                            // aborted by user!
>                            delete csvDlg;
>                            return;
>                        }
>                        delete csvDlg;
>                    }
>                    if (multi_file) {
>                        QString filename=files.value(0, "");
>                        QStringList fileNames;
>                        for (int i=0; i<files.size(); i++) {
>                            fileNames<<QFileInfo(files[i]).fileName();
>                        }
>                        services->log_text(tr("loading [%2] '%1' ...\n").arg(filename).arg(current_format_name));
>                        // insert new record:                  type ID, name for record,           list of files,    initial parameters, which parameters are readonly?
>                        QFRawDataRecord* e=project->addRawData(getID(), tr("Multifile-XY-Curves: %1").arg(fileNames.join(", ")), files, initParams, paramsReadonly);
>                        if (e->error()) { // when an error occured: remove record and output an error message
>                            project->deleteRawData(e->getID());
>                            QMessageBox::critical(parentWidget, tr("QuickFit 3.0"), tr("Error while importing '%1':\n%2").arg(filename).arg(e->errorDescription()));
>                            services->log_error(tr("Error while importing '%1':\n    %2\n").arg(filename).arg(e->errorDescription()));
>                        }
>                        settings->setCurrentRawDataDir(QFileInfo(files.value(0, "")).dir().absolutePath());
>                    } else {
>                        // now we iterate over all files and use QuickFit's progress bar interface (see plugin services)
>                        QStringList list = files;
>                        QStringList::Iterator it = list.begin();
>                        services->setProgressRange(0, list.size());
>                        services->setProgress(0);
>                        int i=0;
>                        while(it != list.end()) {
>                            i++;
>                            QString filename=*it;
>                            if (QFile::exists(filename)) {
>                                services->log_text(tr("loading [%2] '%1' ...\n").arg(filename).arg(current_format_name));
>                                // insert new record:                  type ID, name for record,           list of files,    initial parameters, which parameters are readonly?
>                                QFRawDataRecord* e=project->addRawData(getID(), QFileInfo(filename).fileName(), QStringList(filename), initParams, paramsReadonly);
>                                if (e->error()) { // when an error occured: remove record and output an error message
>                                    project->deleteRawData(e->getID());
>                                    QMessageBox::critical(parentWidget, tr("QuickFit 3.0"), tr("Error while importing '%1':\n%2").arg(filename).arg(e->errorDescription()));
>                                    services->log_error(tr("Error while importing '%1':\n    %2\n").arg(filename).arg(e->errorDescription()));
>                                }
>                                settings->setCurrentRawDataDir(QFileInfo(*it).dir().absolutePath());
>                                ++it;
>                            }
>                            services->setProgress(i);
>                            QApplication::processEvents();
>                        }
>                        services->setProgress(0);
>                    }
>                }
>            }
>        }

In this function, first the user is asked for a set of files that he wants to insert. Currently only CSV-files are supported and for these the program opens a dialog in which the suer can select the CSV-parameters (column separator, decimal separator, ...) and choose the columns that he wants to read for the x-data, y-data and y-errors. Finally the function inserts new RDR objects into the project. Depending on the parameter `multi_file` all files are either summarized by a single RDR, or one RDR is generated per file. In both cases, the same CSV-parameters are used for all files. The multi-file RDR reads one curve from each file and represents it as a single curve. The single-file RDR reads one curve from the file, i.e. only contains a single curve.

The list of files is directly given to the function `project->addRawData()`. It also receives a set of properties in `initParams`, which are used to tell the object about the CSV-parameters.
