This tutorial describes how to write qn RDR plugin for QuickFit. The plugin will simply load a set of curves (X-Y-YError data) from one or more CSV files.

The result of this tutorial is the plugin in `plugins/qfrdrcurve/`

# Create plugin backbone
1. run the bash script `doc/plugin_template_projects/QFRawDataRecord_withUI/instance.sh`
      1. class name `QFRDRCurve`
      2. plugin id: `curves` 
      3. Now the script generates a subfolder `qfrdrcurve` with the plugin project files Initially three classes are created `QFRDRCurvePlugin` in 'qfrdrcurve.h/cpp' which represents the plugin and serves as a factory-class for the actual RDR-objects. The class `QFRDRCurveData` in `qfrdrcurve_data.h/cpp` represents an RDR object class. Finally `QFRDRCurveDataEditor` in `qfrdrcurve_dataeditor.h/cpp/ui`  represents an editor widget, which displays the data in the RDR-editor. The file `qfrdrcurve.pro` is the qmake-project for this plugin and `qfrdrcurve.qrc` contains the resources (e.g. icons from the sub-folder `images`). The sub-folder `help` finally contains the online-help for this plugin, with the main help in `help/curves.html` and a tutorial in `help/tutorial.html`, which is registered in `help/tutorial..ini`.
2. copy the folder `qfrdrcurve` into the plugins folder of the Git-repository and add the following lines to `quickfit3.pro` (if you are a QuickFit main-developer):

        SUBDIRS += plg_qfrdrcurve
        plg_qfrdrcurve.subdir=./plugins/qfrdrcurve
        plg_qfrdrcurve.depends = lib libqf3widgets

    If you are not a main developer, you can alternatively add these lines to the file ```userplugins.inc``` (create it if it does not exist yet and it will be evaluated automatically by ```quickfit3.pro```!)

# Editing the plugin source-code in `qfrdrcurve.h/pp`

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

## RDR Object Factory Method
The following method is a factory method that generates a new RDR object of tzype `QFRDRCurveData` for a specified project. It is called internally by QuickFit!
>     QFRawDataRecord* QFRDRCurvePlugin::createRecord(QFProject* parent) {
>         // factory method: create a QFRawDataRecord objectof the type of this plugin (QFRDRCurveData)
>         return new QFRDRCurveData(parent);
>     }

## RDR Menu Entry:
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

# The RDR data representation in `QFRDRCurveData` in the files `qfrdrcurve_data.h/cpp`

The class that is used to make curve RDR-objects has to be derived from `QFRawDataRecord` and is called `QFRDRCurveData` for this plugin. In addition it implements the interface `QFRDRCurvesInterface` to access a set of curves consisting of (x,y)-datapoints with optional errors in both directions. In addition the interface `QFRDRCurvesPropertiesEditInterface` is implemented, which allows to edit the curve metadata (names, axis-labels, ...). Both interfaces are defined in `lib/qfrdrcurvesinterface.h`. 

## RDR object meta-data

First of all, the class `QFRDRCurveData` need to define/implement some basic house-keeping functions. FIrst for the RDR meta-data (which is mostly the same as the plugin-metadata):

>        /** \brief return type (short type string) */
>        virtual QString getType() const { return "curves"; }
>        /** \brief return type (longer type string, user readable) */
>        virtual QString getTypeName() const { return tr("XY-Curves"); }
>        /** \brief return a small icon (16x16) */
>        virtual QIcon getSmallIcon() const { return QIcon(":/curves/qfrdrcurve_small.png"); }
>        /** \brief return type description */
>        virtual QString getTypeDescription() const { return getTypeName(); }
>        /** \brief return a large icon (32x32) */
>        virtual QIcon getLargeIcon() const { return QIcon(":/curves/qfrdrcurve.png"); }

## Editor Factory Methods

Second we have to provide factory methods to create editor widgets for this data:

>        /** \brief returns the number of additional editor panes for this record */
>        virtual int getEditorCount() { return 1; }
>        /** \brief returns the name for the i-th editor pane */
>        virtual QString getEditorName(int i) {
>            if (i==0) return tr("XY-Curves editor");
>            return QString("");
>        }
>        /** \brief create an object for the i-th editor pane */
>        virtual QFRawDataEditor* createEditor(QFPluginServices* services,  QFRawDataPropertyEditor *propEditor, int i=0, QWidget* parent=NULL) {
>            if (i==0) return new QFRDRCurveDataEditor(services, propEditor, parent);
>            return NULL;
>        }

The RDR editor widget is implemented in `QFRDRCurveDataEditor`, which is explained in the next chapter.

As you can see it is in principle possible to provide more than one editor widget. If several widgets are available, they are displayed in multiple tabs inside the RDR editor (see e.g. the fcs-plugin, where the first editor display the ACFs and the second the countrate-traces, while a third editor provides an FCCS overlay plot).


##Internal Data representation

Internally, `QFRDRCurveData` uses a list of simple structs to represent the curves and it uses the class QFTableModel from `lib/qftablemodel.h/cpp` to read data from CSV files. the latter represents a table of values (numbers, string, ...) and offers a lot of features. The struct is defined as follows:

>         struct CurveData {
>            CurveData();
>            QPointer<QFTableModel> table;
>            bool logX;
>            bool logY;
>            QString name;
>            QString xlabel;
>            QString ylabel;
>            QFRDRCurvesInterface::CurveType type;
>            int xcolumn;
>            int xerrorcolumn;
>            int ycolumn;
>            int yerrorcolumn;
>        };

The interface `QFRDRCurvesInterface` offers these methods to access the data (note the correspondence between struct members and functions!):

>        virtual int curvesGetCount() const;
>        virtual QString curvesGetName(int index) const;
>        virtual QVector<double> curvesGetX(int index) const;
>        virtual QVector<double> curvesGetXError(int index) const;
>        virtual QVector<double> curvesGetY(int index) const;
>        virtual QVector<double> curvesGetYError(int index) const;
>        virtual bool curvesGetLogX(int index) const;
>        virtual bool curvesGetLogY(int index) const;
>        virtual CurveType curvesGetType(int index) const;
>        virtual QString curvesGetXLabel(int index) const;
>        virtual QString curvesGetYLabel(int index) const;

Here are two example implementations of these access functions:

>        QString QFRDRCurveData::curvesGetName(int index) const
>        {
>            if (index>=0 && index<curves.size()) {
>                return curves[index].name;
>            }
>            return QString();
>        }
        
>        QVector<double> QFRDRCurveData::curvesGetX(int index) const
>        {
>            if (index>=0 && index<curves.size()) {
>                int c=curves[index].xcolumn;
>                const QFTableModel* m=curves[index].table;
>                if (m && c>=0 && c<m->columnCount()) {
>                    return m->getColumnDataAsNumbers(c);
>                }
>            }
>            return QVector<double>();
>        }

## Data Reading/Writing From/To Project&Files

Finally we only have to provide two functions to read the curves from the files (when initializing the object) and to write back the curve properties to the project (when the user clicks save). This functionality is implemented in two methods:

>       /** \brief write the contents of the object to a XML file */
>       virtual void intWriteData(QXmlStreamWriter& w);
>       /** \brief read in external data files <b>and</b> data stored in the project file <b>IMPLEMENT IN CHILD CLASSES!</b>
>        *
>        * If \a e is \c NULL then this method should only read the datafiles already saved in the files property.
>        */
>       virtual void intReadData(QDomElement* e=NULL);

The function `intReadData(e)` reads the data from a `QDomElement e` in the project XML-DOM. In addition it uses the QFProperties to store additional meta-data (remember how these were set when add a new RDR, as described above!). NOte that most of these properties are stored with an invisible-flag, so they are neither editable by, nor visible to the user, when he runs QuickFit. Visible properties are displayed towards the bottom of the first tab in an RDR editor window!

>     void QFRDRCurveData::intReadData(QDomElement* e) {
>        // free any old memory
>        clearCurves();
>        // read the datatype
>        QString datatype=getQFProperty("FILETYPE", "CSV_INTERNAL").toString().toUpper().trimmed();
>        // read curves parameters
>        char colsep=qfGetFirstChar(getQFProperty("csv_column_separator", ",").toString(), ',').toLatin1();
>        char decsep=qfGetFirstChar(getQFProperty("decimal_separator", ".").toString(), '.').toLatin1();
>        char commentstart=qfGetFirstChar(getQFProperty("comment_start", "#").toString(), '#').toLatin1();
>        QString headstart=getQFProperty("header_start", ",").toString();
>        QList<int> colXL=stringToIntList(getQFProperty("column_x", "0").toString(), 0);
>        QList<int> colYL=stringToIntList(getQFProperty("column_y", "1").toString(), 1);
>        QList<int> colXErrL=stringToIntList(getQFProperty("column_xerr", "-1").toString(), -1);
>        QList<int> colYErrL=stringToIntList(getQFProperty("column_yerr", "-1").toString(), -1);
>        QList<bool> logXL=stringToBoolList(getQFProperty("logx", "false").toString(), false);
>        QList<bool> logYL=stringToBoolList(getQFProperty("logy", "false").toString(), false);
>        QStringList curveTypeL=getQFProperty("curvetype", QStringList("points")).toStringList();
>        QStringList nameL=getQFProperty("curvename").toStringList();
>        QStringList xlabelL=getQFProperty("xlabel", QStringList()).toStringList();
>        QStringList ylabelL=getQFProperty("ylabel", QStringList()).toStringList();

Each QFProperty is a QVariant, so it may be converted directly to e.g. a string or QStringList. For some properties, QLIst<int> or QList<bool> are required, so we use special conversion methods from the libquickfit to do the conversion from a QString to the desired final type (e.g. `stringToIntList()`  splits a string like `1,2,3,4` into a QList<int> with the entries 1, 2, 3, 4).

Then the function has to read the actual data for the curves from different sources (depending on the property "FILETYPE", stored in the variable `datatype`. In the simplest case, the data comes from external (an) CSV-file(s). Then `datatype=="CSV"` and the function executes this code:

>     if (datatype=="CSV") {
>        QStringList files=getFiles();
>        if (files.size()==1 && (colXL.size()>1 || colYL.size()>1)) {
>            QFTableModel* table=new QFTableModel();
>            table->setReadonly(false);
>            if (table->readCSV(files[0], colsep, decsep, headstart, commentstart)) {
>                table->setReadonly(true);
>                for (int i=0; i<colXL.size(); i++) {
>                    CurveData cd;
>                    cd.table=table;
>                    cd.xcolumn=colXL.value(i,-1);
>                    cd.ycolumn=colYL.value(i,-1);
>                    cd.xerrorcolumn=colXErrL.value(i,-1);
>                    cd.yerrorcolumn=colYErrL.value(i,-1);
>                    cd.logX=logXL.value(i, false);
>                    cd.logY=logYL.value(i, false);
>                    cd.xlabel=xlabelL.value(i, xlabelL.value(0, cd.table->getColumnTitle(cd.xcolumn)));
>                    cd.ylabel=xlabelL.value(i, ylabelL.value(0, cd.table->getColumnTitle(cd.ycolumn)));
>                    cd.name=nameL.value(i, tr("%1 - columns %2/%4 vs. %3/%5").arg(QFileInfo(files[0]).fileName()).arg(cd.xcolumn).arg(cd.ycolumn).arg(cd.xerrorcolumn).arg(cd.yerrorcolumn));
>                    cd.type=QFRDRCurvesInterfaceStringToCurveType(curveTypeL.value(i, curveTypeL.value(0,"points")));
>                    curves.append(cd);
>                }
>            } else {
>                delete table;
>                setError(tr("Error while reading data from CSV file '%1':\n   ERROR PARSING FILE!").arg(files[0]));
>                return ;
>            }
>        } else if (files.size()>=1){
>            for (int i=0; i<files.size(); i++) {
>                CurveData cd;
>                cd.table=new QFTableModel();
>                cd.table->setReadonly(false);
>                if (cd.table->readCSV(files[i], colsep, decsep, headstart, commentstart)) {
>                    cd.table->setReadonly(true);
>                    cd.xcolumn=colXL.value(i,colXL.value(0,-1));
>                    cd.ycolumn=colYL.value(i,colYL.value(0,-1));
>                    cd.xerrorcolumn=colXErrL.value(i,colXErrL.value(0,-1));
>                    cd.yerrorcolumn=colYErrL.value(i,colYErrL.value(0,-1));
>                    cd.logX=logXL.value(i, logXL.value(0, false));
>                    cd.logY=logYL.value(i, logYL.value(0, false));
>                    cd.name=nameL.value(i, nameL.value(0, tr("%1 - columns %2/%4 vs. %3/%5").arg(QFileInfo(files[i]).fileName()).arg(cd.xcolumn).arg(cd.ycolumn).arg(cd.xerrorcolumn).arg(cd.yerrorcolumn)));
>                    cd.xlabel=xlabelL.value(i, xlabelL.value(0, cd.table->getColumnTitle(cd.xcolumn)));
>                    cd.ylabel=xlabelL.value(i, ylabelL.value(0, cd.table->getColumnTitle(cd.ycolumn)));
>                    cd.type=QFRDRCurvesInterfaceStringToCurveType(curveTypeL.value(i, curveTypeL.value(0, "points")));
>                    curves.append(cd);
>                } else {
>                    delete cd.table;
>                    clearCurves();
>                    setError(tr("Error while reading data from CSV file '%1':\n   ERROR PARSING FILE!").arg(files[i]));
>                    return ;
>                }
>            }
>        } else {
>            setError(tr("Error while reading data for RDR '%1':\n   NO FILES ARE ASSOCIATEDC TO THIS RDR!").arg(getName()));
>            return ;
>        }

Now we have to distinguish two cases:
1. There is one file, but `column_x` or `column_y` (and possibly the other properties) contains a list of integer numbers. This means that for each pair of entries in these lists represents one curve, which is based on the same file. E.g. if the lists are `X: 0,3,5` and `Y: 1,4,6`, then we have three curves, one of columns 0vs.1, one of column 3vs.4 and one of 5vs.6. This is covered by the branch `if (files.size()==1 && (colXL.size()>1 || colYL.size()>1)) { ... }`. 
2. The other case are multiple files with either single-numbers for `column_x` and `column_y`, or lists for each. In the first case, the same columns are read from different files and each file corresponds to its own curve. In the second case, columns are specified specifically for each file.

Note: In both cases, if a value is missing in any of the properties lists, the first entry in these lists is used as a default. If this is missing also (or the list is totally empty), a pre-defined default value is used!

ALso Note: Errors are reported by calling `setError()` which sets the error-state of the QFRawDataRecord and stores an error message, which is automatically written to the project LOG and displayed to the user!

The second source of data is `datatype=="CSV_INTERNAL"`. This case is equivalent to one file with multiple curves, but the data is not read from a file, but from the project-XML, or (if empty) from the QFProperty "CSV":

>        QString csv;
>        if (e) {
>            QDomElement te=e->firstChildElement("internal_csv");
>            csv=te.text();
>        }
>        if (csv.isEmpty()) {
>            csv=getQFProperty("CSV", "").toString();
>        }

Such a string, containing data can be read using `QFTableModel::fromCSV()`. The full source-code of this Branch is:

>     } else if (datatype=="CSV_INTERNAL") {
>         QString csv;
>         if (e) {
>             QDomElement te=e->firstChildElement("internal_csv");
>             csv=te.text();
>         }
>         if (csv.isEmpty()) {
>             csv=getQFProperty("CSV", "").toString();
>         }
>         if (csv.size()>0) {
>             QFTableModel* table=new QFTableModel();
>             table->setReadonly(false);
>             if (table->fromCSV(csv, colsep, decsep, headstart, commentstart,0,0,true)) {
>                 table->setReadonly(true);
>                 for (int i=0; i<colXL.size(); i++) {
>                     CurveData cd;
>                     cd.table=table;
>                     cd.xcolumn=colXL.value(i,-1);
>                     cd.ycolumn=colYL.value(i,-1);
>                     cd.xerrorcolumn=colXErrL.value(i,-1);
>                     cd.yerrorcolumn=colYErrL.value(i,-1);
>                     cd.logX=logXL.value(i, false);
>                     cd.logY=logYL.value(i, false);
>                     cd.xlabel=xlabelL.value(i, xlabelL.value(0, cd.table->getColumnTitle(cd.xcolumn)));
>                     cd.ylabel=xlabelL.value(i, ylabelL.value(0, cd.table->getColumnTitle(cd.ycolumn)));
>                     cd.name=nameL.value(i, tr("columns %1/%3 vs. %2/%4").arg(cd.xcolumn).arg(cd.ycolumn).arg(cd.xerrorcolumn).arg(cd.yerrorcolumn));
>                     cd.type=QFRDRCurvesInterfaceStringToCurveType(curveTypeL.value(i, curveTypeL.value(0,"points")));
>                     curves.append(cd);
>                 }
>             } else {
>                 delete table;
>                 setError(tr("Error while reading internal CSV data for RDR '%1':\n   ERROR PARSING DATA!").arg(getName()));
>                 return ;
>             }
>         } else {
>             setError(tr("Error while reading internal CSV data for RDR '%1':\n   NO DATA PROVIDED IN PROJECT!").arg(getName()));
>             return;
>         }
>     } else {
>         setError(tr("Error while reading data for RDR '%1':\n   UNKNOWN DATATYPE '%2'!").arg(getName()).arg(datatype));
>         return;
>     }


When storing a curve-RDR we only have to save the meta-data, as the actual curve-data cannot be editor. Therefore the method `` is significantly simpler. However it uses some custom macros to save some repeated writing. They basically collect a given property from all curves and store them as a QStringList or a list of ints/strings:

>        #define COLLECTSTRINGCURVEPROPS(prop,pname) { \
>            QStringList lst; \
>            for (int i=0; i<curves.size(); i++) {\
>                lst<<curves[i].prop;\
>            } \
>            setQFProperty(pname,lst,false,false);\
>        }
>        #define COLLECTINTCURVEPROPS(prop,pname) { \
>            QStringList lst; \
>            for (int i=0; i<curves.size(); i++) {\
>                lst<<QString::number(curves[i].prop);\
>            } \
>            setQFProperty(pname,lst.join(","),false,false);\
>        }
>        #define COLLECTBOOLCURVEPROPS(prop,pname) { \
>            QStringList lst; \
>            for (int i=0; i<curves.size(); i++) {\
>                lst<<(curves[i].prop?"true":"false");\
>            } \
>            setQFProperty(pname,lst.join(","),false,false);\
>        }
>        #define COLLECTCURVETYPECURVEPROPS(prop,pname) { \
>            QStringList lst; \
>            for (int i=0; i<curves.size(); i++) {\
>                lst<<QFRDRCurvesInterfaceCurveTypeToString(curves[i].prop);\
>            } \
>            setQFProperty(pname,lst,false,false);\
>        }
 
Here is the actual writer function:
       
>        void QFRDRCurveData::intWriteData(QXmlStreamWriter& /*w*/) {
>            COLLECTSTRINGCURVEPROPS(name, "curvename");
>            COLLECTSTRINGCURVEPROPS(xlabel, "xlabel");
>            COLLECTSTRINGCURVEPROPS(ylabel, "ylabel");
>            COLLECTCURVETYPECURVEPROPS(type, "curvetype");
>            COLLECTINTCURVEPROPS(xcolumn, "column_x");
>            COLLECTINTCURVEPROPS(ycolumn, "column_y");
>            COLLECTINTCURVEPROPS(xerrorcolumn, "column_xerr");
>            COLLECTINTCURVEPROPS(yerrorcolumn, "column_yerr");
>        }

# RDR Editor Widget
Finally we are left with defining an editor widget for our new RDR, which is displayed in the RDR editor window (on the second tab). This widget is defined in the class `QFRDRCurveDataEditor` in the files `qfrdrcurve_dataeditor.h/cpp/ui`. This class is derived from `QFRawDataEditor`, which is a QWidget-decsendent that adds usefull methods to define an editor. We use the Qt-UI-editor to create a simple GUI, which is set up around a central `QFPlotter` widget, which will display the curves. ABove the widget, a QComboBox `cmbCurve` allows the user to select one of the available curves. Below the plot, several widgets allow to edit the plot meta-data.

The class `QFRDRCurveDataEditor` implements two functions that react to major events for the widget:

First the function `connectWidgets()` is called whenever the widget should display the contents of a different (or no) QFRawDataRecord:

>        void QFRDRCurveDataEditor::connectWidgets(QFRawDataRecord* current, QFRawDataRecord* old) {
>            // this functions connects to a new QFRawDataRecord which could also be NULL, so
>            // you will have to connect and disconnect the signals! This is called whenever
>            // a user navigates to the next record.
>            // here is a basic skeleton:
>            disConnectWidgets(false);
>        
>            QFRDRCurveData* m=qobject_cast<QFRDRCurveData*>(current); // check whether we have the right QFRawDataRecord class
>        
>            if (m) {
>                // if so (and if current!=NULL anyways), fill the widget with the data
>                rawDataChanged();
>            } else {
>                ui->plotter->clearGraphs();
>            }
>        }

It uses `disConnectWidgets(false)` to disconnect any signal/slots that connect widgets and functions in this class (that e.g. react to user input). The it calls `rawDataChanged()` which updates the data in the widget. This function is calso connected to the SIGNAL 'rawDataChanged()' of the current `QFRawDataRecord`, which is emitted whenever the core data changes (and also by the `curveSet..()` functions that are used to edit the curve metadata!). This function has the following code:

>        void QFRDRCurveDataEditor::rawDataChanged() {
>            // emitted when the raw data changes 
>        
>            // check for correct RDR object in current
>            QFRDRCurveData* m=qobject_cast<QFRDRCurveData*>(current);
>            if (!m) return;
>        
>            // disconnect widgets, so we can edit their contents
>            disConnectWidgets(false);
>        
>            // add new curves to cmbCurve
>            ui->cmbCurve->clear();
>            for (int i=0; i<m->curvesGetCount(); i++) {
>                ui->cmbCurve->addItem(tr("%1: %2").arg(i+1).arg(m->curvesGetName(i)));
>            }
>            ui->cmbCurve->setCurrentIndex(m->getQFProperty("QFRDRCurveDataEditor/currentCurve", 0).toInt()); // read last curve
>        
>            // reconnect widgets
>            disConnectWidgets(true);
>        
>            // update plot/widgets
>            currentCurveChanged(ui->cmbCurve->currentIndex());
>        }

It disconnects all widgets, clears the QComboBox that display the list of available curves and fills it with the currently available curves again. Finally it calls `currentCurveChanged(ui->cmbCurve->currentIndex())`, which updates the actual metadata-widgets and the plot:

>        void QFRDRCurveDataEditor::currentCurveChanged(int curve)
>        {
>            // check for correct RDR object in current
>            QFRDRCurveData* m=qobject_cast<QFRDRCurveData*>(current);
>            if (!m) return;
>        
>            disConnectWidgets(false);
>        
>            // store current curve (to a non-user-editable/visible QFProperty
>            if (curve>=0) m->setQFProperty("QFRDRCurveDataEditor/currentCurve", curve, false, false);
>        
>            // set metadata widgets
>            ui->edtName->setText(m->curvesGetName(curve));
>            ui->edtLabelX->setText(m->curvesGetXLabel(curve));
>            ui->edtLabelY->setText(m->curvesGetYLabel(curve));
>            ui->chkLogX->setChecked(m->curvesGetLogX(curve));
>            ui->chkLogY->setChecked(m->curvesGetLogY(curve));
>            ui->cmbType->setCurrentIndex((int)m->curvesGetType(curve));
>        
>            // disable plot-updates while we edit the plot data
>            ui->plotter->set_doDrawing(false);
>            JKQTPdatastore* ds=ui->plotter->getDatastore();
>        
>            // clear plots and datastore
>            ui->plotter->clearGraphs(true);
>            ds->clear();
>        
>            // set plot properties
>            ui->plotter->getXAxis()->set_axisLabel(m->curvesGetXLabel(curve));
>            ui->plotter->getXAxis()->set_logAxis(m->curvesGetLogX(curve));
>            ui->plotter->getYAxis()->set_axisLabel(m->curvesGetYLabel(curve));
>            ui->plotter->getYAxis()->set_logAxis(m->curvesGetLogY(curve));
>        
>            // add new plot:
>            switch(m->curvesGetType(curve)) {
>                case QFRDRCurvesInterface::ctPoints: {
>                        JKQTPxyLineErrorGraph* plt=new JKQTPxyLineErrorGraph(ui->plotter);
>                        plt->set_drawLine(false);
>                        plt->set_symbol(JKQTPfilledCircle);
>                        plt->set_title(m->curvesGetName(curve));
>                        if (m->curvesGetX(curve).size()>0) plt->set_xColumn(ds->addCopiedColumn(m->curvesGetX(curve), "x-data"));
>                        if (m->curvesGetY(curve).size()>0) plt->set_yColumn(ds->addCopiedColumn(m->curvesGetY(curve), "y-data"));
>                        if (m->curvesGetXError(curve).size()>0) plt->set_xErrorColumn(ds->addCopiedColumn(m->curvesGetX(curve), "x-error"));
>                        if (m->curvesGetYError(curve).size()>0) plt->set_yErrorColumn(ds->addCopiedColumn(m->curvesGetX(curve), "y-error"));
>                        ui->plotter->addGraph(plt);
>                    } break;
>                case QFRDRCurvesInterface::ctLines: {
>                        JKQTPxyLineErrorGraph* plt=new JKQTPxyLineErrorGraph(ui->plotter);
>                        plt->set_drawLine(true);
>                        plt->set_symbol(JKQTPnoSymbol);
>                        plt->set_title(m->curvesGetName(curve));
>                        if (m->curvesGetX(curve).size()>0) plt->set_xColumn(ds->addCopiedColumn(m->curvesGetX(curve), "x-data"));
>                        if (m->curvesGetY(curve).size()>0) plt->set_yColumn(ds->addCopiedColumn(m->curvesGetY(curve), "y-data"));
>                        if (m->curvesGetXError(curve).size()>0) plt->set_xErrorColumn(ds->addCopiedColumn(m->curvesGetX(curve), "x-error"));
>                        if (m->curvesGetYError(curve).size()>0) plt->set_yErrorColumn(ds->addCopiedColumn(m->curvesGetX(curve), "y-error"));
>                        ui->plotter->addGraph(plt);
>                    } break;
>                case QFRDRCurvesInterface::ctBars: {
>                        JKQTPbarHorizontalGraph* plt=new JKQTPbarHorizontalGraph(ui->plotter);
>                        plt->set_title(m->curvesGetName(curve));
>                        if (m->curvesGetX(curve).size()>0) plt->set_xColumn(ds->addCopiedColumn(m->curvesGetX(curve), "x-data"));
>                        if (m->curvesGetY(curve).size()>0) plt->set_yColumn(ds->addCopiedColumn(m->curvesGetY(curve), "y-data"));
>                        if (m->curvesGetXError(curve).size()>0) plt->set_xErrorColumn(ds->addCopiedColumn(m->curvesGetX(curve), "x-error"));
>                        if (m->curvesGetYError(curve).size()>0) plt->set_yErrorColumn(ds->addCopiedColumn(m->curvesGetX(curve), "y-error"));
>                        ui->plotter->addGraph(plt);
>                    } break;
>             }
>            
>            // zoom full range and re-activate plotting and update plot
>            ui->plotter->zoomToFit();
>            ui->plotter->set_doDrawing(true);
>            ui->plotter->update_plot();
>        
>            disConnectWidgets(true);
>        }

The last functionw e need in the editor class is a slot that is called when the user edits a text. It is:

>        void QFRDRCurveDataEditor::curveMetadataEdited()
>        {
>            // check for correct RDR object in current
>            QFRDRCurveData* m=qobject_cast<QFRDRCurveData*>(current);
>            if (!m) return;
>            // disconnect widgets
>            disConnectWidgets(false);
>            // write curve data
>            int curve=ui->cmbCurve->currentIndex();
>            if (curve>=0) {
>                m->curvesSetName(curve, ui->edtName->text());
>                if (curve>=0 && curve<ui->cmbCurve->count()) ui->cmbCurve->setItemText(curve, ui->edtName->text());
>                m->curvesSetXLabel(curve, ui->edtLabelX->text());
>                m->curvesSetYLabel(curve, ui->edtLabelY->text());
>                m->curvesSetLogX(curve, ui->chkLogX->isChecked());
>                m->curvesSetLogY(curve, ui->chkLogY->isChecked());
>                m->curvesSetTypeI(curve, ui->cmbType->currentIndex());
>            }
>            // eat all intermediate events
>            QApplication::processEvents();
>            // reconnect widgets
>            disConnectWidgets(true);
>            // replot, as the plot may have changed:
>            if (curve>=0) currentCurveChanged(curve);
>        }

# Example Data & Online-Help
The `plugins/qfrdrcurve` directory contains a subdir `plugins/qfrdrcurve/examples`. This directory contains several test-dataset and example projects for this plugin. Its contents will be automatically installed by the QuickFit 3 installer 8on WIndows/MacOS X), if you bind the plugin into the QuickFit 3 main project!!!

# Add parser functions that allow to access the curve-data
In many cases it is convenient to be able to access the data from an RDR with functions in the internal expression parser `QFMathParser`, e.g. to read curve-data into a table. To register such functions, you simply have to define the function as a C-function `fParserFunction()` and then call

>        QFMathParser::addGlobalFunction("parser_function_name", fParserFunction);

when the plugin is initialized, i.e. add a function

>        virtual void init();

To the class `QFRDRCurvePlugin` and register all functions there. It is good practice to simply collect all these function in an additional CPP/H-file, e.g. `qfrdrcurveparserfunctions.h/cpp`. One typical parser function looks like this:

>        // res is the function result, params is a vector of the function parameters and n is its count. 
>        // The final parameter p is a pointer to the QFMathParser object that can e.g. be used for error reporting.
>        void fCurve_getCount(qfmpResult &res, const qfmpResult *params, unsigned int n, QFMathParser *p)
>        {
>            // default return value is invalid
>            res.setInvalid();
>            // get a pointer to the current QFProject
>            QFProject* p=QFPluginServices::getInstance()->getCurrentProject();
>            if (p)  {
>                // the first parameter has to be a number (qfmpDouble) and specifies the RDR ID
>                int evalID=-1;
>                if (n==1 && params[0].isUInt()) {
>                    evalID=params[0].toInteger();
>                    // get the specified RDR from the project and check whether it is a curve RDR (i.e. implements the interface QFRDRCurvesInterface)
>                    QFRDRCurvesInterface* rdr=dynamic_cast<QFRDRCurvesInterface*>(p->getRawDataByID(evalID));
>                    if (rdr ) {
>                        // if all is OK, return the nuber of curves in the RDR
>                        res.setDouble(rdr->curvesGetCount());
>                    } else {
>                        // report an error
>                        parser->qfmpError(QObject::tr("curve_getcount(rdrid): the specified RDR is no curve record"));
>                        res.setInvalid();
>                        return;
>                    }
>                } else {
>                    parser->qfmpError(QObject::tr("curve_getcount(rdrid) needs one unsigned integer arguments (%1 given)").arg(n));
>                    res.setInvalid();
>                    return;
>                }
>            }
>        }

This function returns the number of curves in a curve RDR. A second function will return the x-data of a specified curve in a given RDR:

>        void fCurve_getDataX(qfmpResult &res, const qfmpResult *params, unsigned int n, QFMathParser *p)
>        {
>            res.setInvalid();
>            QFProject* p=QFPluginServices::getInstance()->getCurrentProject();
>            if (p)  {
>                int RDRID=-1;
>                if (n>=1 && n<=2 && params[0].type==qfmpDouble) {
>                    RDRID=params[0].toInteger();
>                    QFRDRCurvesInterface* rdr=dynamic_cast<QFRDRCurvesInterface*>(p->getRawDataByID(RDRID));
>                    int curve=0;
>                    if (n>=2 && params[1].type==qfmpDouble ) {
>                        curve=params[1].toInteger();
>                    } else  if (n<=0 || n>2){
>                        parser->qfmpError(QObject::tr("curve_getx(rdrid, curve=0) requires 1-2  integer arguments (%1 given)").arg(n));
>                        res.setInvalid();
>                        return;
>                    }
>                    if (rdr && curve>=0 && curve<rdr->curvesGetCount()) {
>                        res.setDoubleVec(rdr->curvesGetX(curve));
>                    } else {
>                        if (!rdr) {
>                            parser->qfmpError(QObject::tr("curve_getx(rdrid, curve=0): the specified RDR is no curve record"));
>                            res.setInvalid();
>                            return;
>                        } else if (!(curve>=0 && curve<rdr->curvesGetCount())) {
>                            parser->qfmpError(QObject::tr("curve_getx(rdrid, curve=0): the specified curve (%1) is not available in the RDR (only %2 curves are available)").arg(channel).arg(rdr->curvesGetCount()));
>                            res.setInvalid();
>                            return;
>                        }
>                    }
>                } else {
>                    parser->qfmpError(QObject::tr("curve_getx(rdrid, curve=0) needs 1-2 integer arguments (%1 given)").arg(n));
>                    res.setInvalid();
>                    return;
>                }
>            }
>        }


This function basically works like the last one, but has an additrional optional parameter to specify a curve inside the RDR (default is 0):
1. get a pointer to the current QFProject
2. read the RDR ID from the function parameters
3. get a pointer to the specified RDR and cast it to the QFRDRCurvesInterface interface, used to access the data
4. now read the curve and check whether it is available in the RDR.
5. if the curve and RDR are OK, return the X-data as vector, otherwise return an invalid result and emit an error message.

The online-help for the parser function follows a special format. It is stored in the file `plugins/qfrdrcurve/help/parserreference/curves.html`. This file has to be referenced in a file `plugins/qfrdrcurve/help/parserref.inc` with the following contents that adds a link to the main parser function reference:

>        <li><b><a href="$$plugin_info:helpdir:curves$$/parserreference/curve.html">Curve RDR data access</a></b></li>

In addition, you have to add these lines to the function QFRDRCurvePlugin::init(), which finally registers the parser online-help directory:

>            QFPluginServices::getInstance()->appendOrAddHTMLReplacement("qfmathparser_ref", QString("$$insert:%1/parserref.inc$$").arg(QFPluginServices::getInstance()->getPluginHelpDirectory(getID())));
>            QStringList sl=QFPluginServices::getInstance()->getGlobalConfigValue("QFMathParser_ref").toStringList();
>            sl.append(QFPluginServices::getInstance()->getPluginHelpDirectory(getID())+QString("/parserreference/"));
>            QFPluginServices::getInstance()->setGlobalConfigValue("QFMathParser_ref", sl);           
>            QFPluginServices::getInstance()->addQFMathParserRefernceDir(QFPluginServices::getInstance()->getPluginHelpDirectory(getID())+QString("/parserreference/"));

The first line adds the `parserref.inc` file to the help replace `$$qfmathparser_ref$$`, which is used to display a list of all parser-reference help pages. The remaining four add the directory with the parser refernce HTML file to the central list of such directories.
