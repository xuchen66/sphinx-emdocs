.. _dynamic_script_toolbars:

SerialEM Note: Dynamic Script ToolBars
======================================
  
:Author: Chen Xu
:Contact: <chen.xu@umassmed.edu>
:Date_Created: Dec. 1, 2026
:Last_Updated: Dec. 1, 2026

.. glossary::

   Abstract
      Now it is possible to have dynamic toolbars! Not only the color on 
      the individual toolbar button can be displayed dynamically, but also       
      the "script" names. This provide huge flexibility to customize your
      toolbar buttons. 
    
      In this quick note, I show you how to do this with a couple of examples.


.. _open_close_valves:

Open & Close Column Valves
--------------------------

Below is Toolbar with changed colors and names. Play attention to 2nd and 3rd buttons. 

**Fig.1 Dynamic Script ToolBars with Colored and Name Change**

.. image:: ../images/DynamicColorToolbars.png
..   :height: 361 px
..   :width: 833 px
   :scale: 20 %
   :alt: colored Toolbar
   :align: center

The 2nd one is a single script to open or close the Gun and Column Valves. Here, I trid 
to mimic the button on SerialEM "Microscope" Control Panel. The script is as below.

.. code-block:: ruby

  ScriptName Valves
  ImposeToolbarScriptName 0 -1 $ScriptName
  SuppressReports
  
  ReportColumnOrGunValve
  If $repVal1 == 1 ## currently open
     YesNoBox Close Column Valves?
     If $repVal1 == 1
        ImposeToolbarScriptName 0 1 Open Valves
        ImposeToolbarColor 2 0 Yellow
        SetColumnOrGunValve 0
     else
        Echo Do nothing.
        ImposeToolbarScriptName 0 1 Close Valves
        ImposeToolbarColor 2 0 14 235 57
     endif
  Else
     YesNoBox Open Column Valves?
     If $repVal1 == 1
        ImposeToolbarScriptName 0 1 Close Valves
        ImposeToolbarColor 2 0 14 235 57
        SetColumnOrGunValve 1
     else
        Echo Do nothing.
        ImposeToolbarScriptName 0 1 Open Valves
        ImposeToolbarColor 2 0 Yellow
     endif
  Endif

.. _set_c2_obj_apertures:

Set C2 and Obj Apertures
------------------------

The 3rd button in above Fig.1 is to set control C2 and Obj apertures. In the end, the button show the two apertures sizes.
Below the dialogs from command "ManyChoiceBoxes".

**Fig.2 ManyChoiceBoxes dialogs for Aperture selection**

.. image:: ../images/select-C2-Obj-apertures.png
..   :height: 361 px
..   :width: 833 px
   :scale: 10 %
   :alt: colored Toolbar
   :align: center

The script is as below:

.. code-block:: ruby

  ScriptName Apertures
  ToolbarFillColor gold
  ImposeToolbarScriptName 0 -1 $ScriptName
  
  C2 = { 150 70 50 30 }
  Obj = { 100 70 0 }
  LocalLoopIndexes
  
  ParseQuotedStrings 1
  C2Header = { 'Please select C2 Aperture' }
  ObjHeader = { 'Please select Obj Aperture' }
  
  ## C2
  ReportApertureSize C2 C2Size
  Loop $#C2 ind
     if $C2Size == $C2[$ind]
        cvar = $ind
     endif
  EndLoop
  
  # since cvar is a 0-based index for radio selection
  cvar = $cvar - 1
  ManyChoiceBox 1 C2Header C2 cvar
  #echo cvar = $cvar
  #echo repVal1 = $repVal1
  if $repVal1 != -1
   #  echo repVal1 = $repVal1
   #  echo cvar = $cvar
     cvar = $cvar + 1
     CApt = $C2[$cvar]
    # echo target CApt = $C2[$cvar]
  else
     if $repVal1 == -1
  #      echo echo repVal1 = $repVal1
        echo No nothing for C2
        CApt = $C2Size
     endif
  Endif
  echo -------------------
  
  ## OBJ
  ReportApertureSize Obj ObjSize
  Loop $#Obj ind
     if $ObjSize == $Obj[$ind]
        ovar = $ind - 1
     endif
  EndLoop
  
  ManyChoiceBox 1 ObjHeader Obj ovar
  if $repVal1 != -1
     ovar = $ovar + 1
     OApt = $Obj[$ovar]
   #  echo OApt = $Obj[$ovar]
  else
     if $repVal1 == -1
  #      echo Do nothing for OBJ
        OApt = $ObjSize
     endif
  Endif
  
  #echo CApt = $CApt
  #echo OApt = $OApt
  SetApertureSize C2 $CApt
  SetApertureSize O $OApt
  
  ImposeToolbarScriptName 0 1 $CApt     $OApt



