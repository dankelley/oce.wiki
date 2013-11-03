Issues:

1. figure out whether this is e.g. ``bin`` work or ``boxcar`` work.  I think the former, since (a) that's what I've used in existing functions and (b) boxcar calls to mind equal-sized bins.

2. Use STL to speed up bin finding (making it log(n) in cost, as opposed to n).  Sample code of tests:

```
    double bin_data[] = {1.0, 2.0, 3.0, 4.0, 5.0};
    std::vector<double> bins(bin_data, bin_data+5); // the 5 is length
    std::sort (v.begin(), v.end()); // prob not needed in our case
    std::vector<double>::iterator lower_bound;
    lower_bound = std::lower_bound (bins.begin(), bins.end(), 3.5);
    Rprintf("lower_bound for 3.5 is %d\n", (lower_bound - bins.begin()));

```