**Tsgenerator purpose:**
  
   * Main purpose of tsgenrator is to generate typescript for the classes which are following ‘@Service’ and 
    ‘@JsType’annotation.
  
   *  Tsgenerator has three helper modules which helps in generating typescript which are as follows:
  
     1.Grammar:- This module is specially meant for handling all data types.
   
     2.Visitors: -The main purpose in designing visitors module is,it scans the type and invokes appropriate 
      grammar for it.
    
     3.Writer:- Generates typescript type definitions for given module in internal module format.
  
  **Tsgenerator working:**
  
*    To generate typescript, tsgenerator uses simple Jackson library, this library helps tsgenerator to 
     understand class structure and annotations which are in json library.
   
    *  There is one important step in tesgenerator is,to get all classes and interfaces annotated with specified 
     annotation to generate typescript,in this case we are considering only '@Service' annotation. 
   
   *   To get all classes and interfaces annotated with specified annotation,there is scanning mechanism performed in tsgenerator,which scans all classes and interfaces with specified annotation.  
   
    *  After getting all classes it generates typescript for them and adds callback parameter automatically to the class name and all methods belonging to that class. 

   **Addition of callback parameter:**
      
   *  There is one property file named as 'config.properties' which is present in appops-infra- tsgenerator/src/main/resources.
   
    * This property file contains callback parameters and return types, which will be getting added to the generated type script file. 
             