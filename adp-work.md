Check speed and accuracy of reduced-dimension xyz2enu rotation, for fixed headings, etc.

1. create datasets
=============

    beam <- read.oce("/data/archive/sleiwex/2008/moorings/m09/adp/rdi_2615/raw/adp_rdi_2615.000", 
        from=as.POSIXct("2008-06-27", tz="UTC"), 
        to=as.POSIXct("2008-07-01", tz="UTC"))
    xyz <- adp.beam2xyz(beam)
    n <- length(xyz$data$ts$time)
    a <- xyz
    a$data$ts$heading<- rep(295, n)
    a$data$ts$pitch <- rep(-2.93, n)
    a$data$ts$roll <- rep(5.36, n)
    b <- xyz
    b$data$ts$heading<- 295
    b$data$ts$pitch <- (-2.93)
    b$data$ts$roll <- 5.36</pre></code>

Thus, ``a`` has a list of (constant) angles, while ``b@``has just one angle.   As of 2010-08-31, ``adp.xyz2enu()`` will notice this difference, and use a simplified matrix operation for ``b``.  The question is: will it be faster, and will it give the same results?

Test speed
========

    system.time(enu.a <- adp.xyz2enu(a))
     user  system elapsed 
          3.457   0.533   3.964 
    system.time(enu.b <- adp.xyz2enu(b))
      user  system elapsed 
          1.644   0.451   2.077 


Test accuracy
===========

    var(enu.a$data$ma$v - enu.b$data$ma$v, na.rm=TRUE)
        [1] 2.734102e-37


