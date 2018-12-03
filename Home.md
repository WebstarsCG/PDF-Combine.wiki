# PDF::Composite wiki!

## Minimal Sample
```perl 
  # Load Module
  use PDF::Composite; 
 
  # object instance with configuration                             
  my $d = new PDF::Composite();

  # set content dir
  $d->setContentDir("screens/jpg");
        
  # set output file name
  $d->setFileOut("pdfs/perl_website_jpg_screens_bulk.pdf");          
  
  # custom text
  $d->addContent({'font_size'=>13,                        
                  'font'     =>'Helvetica-bold',                         
                  'pos'      => {'x'  =>1210,
                                 'y'  =>650},                        
                  'text'     => '| PDF::Composite'});
                   
  print "Content-type:text/html\n\n";

  # file process
  if($d->process()){            
       print "File Created ".
              "<a href=".$d->getFileOut()." target='_blank'>Open File</a><br>";           
  }else{            
       print "Error";    
  }
 
```
## Methods
### Object Initiation 
```perl
 # include lib
        use PDF::Composite;        
        
        # object instance with configuration                             
        my $d = new PDF::Composite();
```