## J59513 Print Product Labels
A single request screen is provided for a product. Pack sizes are recommended and quantities can be specified for front label, hazard back label, and carton labels. All of which print on different printers and the print stream is provided by different platforms. Print Can Labels from four sources: 
                          
### Bulk Work Order

1. List all pack sizes

2. For each pack size to print:

* Check for Lot Master Record

* Create if not found

* Update Expiration Date if blank. Use Work Order close. If blank use today.

* Use Lot No of Bulk for all canned item

* Canning work orders will be created with a scan/entry process after canning is done

### Canning Work Order - RMs and SMs

1. List pack size of finished good

2. Lot Master is created with Work Order

3. Print using same routine as above

### Lot Number - Reprint or Repack

1. Find Bulk Work Order 
                                  
2. Process as No. 1 above

### Purchase Order                                           
1. Show only pack sizes on PO

2. Bring forward quantity on PO

3. Error condition is no Lot Master

### Dependencies
1. TL Ashford

2. Custom font, Garamond, from TL Ashford

4. Update Expiration Date using today's date