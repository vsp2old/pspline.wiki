# Pspline

Welcome to your new gem! In this directory, you'll find the files you need to be able to package up your Ruby library into a gem. Put your Ruby code in the file `lib/pspline`. To experiment with that code, run `bin/console` for an interactive prompt.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'pspline'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install pspline

## Usage

# 1. abstruct

Pspline interpolation libraly implemented in C-Extensions.

# 2. usage in ruby script file
require 'pspline'   
include PSPLINE   
   
obj = Bspline.new(...)   
...or   
obj = Pspline.new(...)   
...

# 3. class
Module 'PSPLINE' has 2 classes, Bspline and Pspline.
## 3.1 Basic interpolation without boundary condition
PSPLINE::Bspline.new([*plist*], *n*, *j*)   

- *plist*   
[*x1,y1*],...,[*xn,yn*]   
Note) _x1_<,...,<_xi_<,...,<_xn_ must be ascending order.   
- *n*   
number of data points   
- *j*   
degree of the polynominal   

See Example 1.   

## 3.2 Interpolation with boundary condition by additional data points
PSPLINE::Bspline.new([*plist*,*clist*], *n*, *j*)   

- *plist*   
[*x1,y1*],...,[*xn,yn*]   
Note) _x1_<,...,<_xi_<,...,<_xn_ must be ascending order.   
- *clist*   
[*xn+1,yn+1*],...,[*xn+j-1,yn+j-1*]   
- *n*   
number of data points   
- *j*   
degree of the polynominal   

See Example 2.   

## 3.3 Interpolation with boundary condition by differential value
PSPLINE::Bspline.new([*plist*,*clist*], *n*, *j*, *dlist*)

- *plist*   
[*x1,y1*],...,[*xn,yn*]   
Note) _x1_<,...,<_xi_<,...,<_xn_ must be ascending order.   
- *clist*   
[*xn+1,yn+1*],...,[*xn+j-1,yn+j-1*]   
- *n*   
number of data points   
- *j*   
degree of the polynominal   
- *dlist*   
[*d1*,...,*dj-1*]

See Example 3.   

## 3.4 Interpolation with period boundary condition
PSPLINE::Bspline.new([*plist*], *n*, *j*, 1)   

- *plist*   
[*x0,y0*],...,[*xn,yn*]   
Note) _x0_<,...,<_xi_<,...,<_xn_ must be ascending order and _yn_ = _y0_   
- *n*   
number of data points   
- *j*   
degree of the polynominal   

See Example 4.   

## 3.5 One variable M dimension parametric interpolation
PSPLINE::Pspline.new([*ylist*],[*xlist*],[*n*],[*j*],[0])   

- *ylist*   
[*y1*,...,_ym_],...,[*yn*,...,_yn+m-1_]   
- *xlist*   
[_x1_,...,_xn_]   
Note) _x1_<,...,<_xi_<,...,<_xn_ must be ascending order.   
- _n_   
number of data points   
- _j_   
degree of the polynominal   

See Example 5.   

PSPLINE::Bspline.new([_xylist_], _n_, _j_)   

- _xylist_   
[_x1_, _y1_,...,_ym_],...,[_xn_, _yn_,...,_yn+m-1_]   
Note) _x1_<,...,<_xi_<,...,<_xn_ must be ascending order.   
- _n_   
number of data points   
- _j_   
degree of the polynominal   

See Example 6.   

## 3.6 One variable M dimension parametric period interpolation
PSPLINE::Pspline.new([_ylist_],[_xlist_],[_n_],[_j_],[1])   

- _ylist_   
[_y0_,...,_ym-1_],..,[_yn-1_,...,_yn+m-2_]   
- _xlist_   
[_x0_,...,_xn_]   
Note) _x0_<,...,<_xi_<,...,<_xn_ must be ascending order.   
- _n_   
number of data points   
- _j_   
degree of the polynominal   

See Example 7.   

PSPLINE::Bspline.new([_xylist_], _n_, _j_, 1)   

- _xylist_   
[_x0_, _y0_,...,_ym-1_],...,[_xn_, _yn_,...,_yn+m-1_]   
Note) _x0_<,...,<_xi_<,...,<_xn_ must be ascending order and _yn_ = _y0_,...,_yn+m-1_ = _ym-1_   
- _n_   
number of data points   
- _j_   
degree of the polynominal   

See Example 8.   

## 3.7 One variable M dimension Riesenfeld interpolation
PSPLINE::Pspline.new([_ylist_],[_xlist_],[_n_],[_j_],[2])   

- _ylist_   
[_y1_,...,_ym_],...,[_yn_,...,_yn+m-1_]   
- _xlist_   
[_x1_,...,_xn_]   
Note) _x1_<,...,<_xi_<,...,<_xn_ must be ascending order.   
- _n_   
number of data points   
- _j_   
degree of thepolynominal   

See Example 9.   

PSPLINE::Bspline.new([_xylist_], _n_, _j_, 2)   

- _xylist_   
[_x1_, _y1_,...,_ym_],...,[_xn_, _yn_,...,_yn+m-1_]   
Note) _x1_<,...,<_xi_<,...,<_xn_ must be ascending order.   
- _n_   
number of data points   
- _j_   
degree of the polynominal   

See Example 10.   

## 3.8 One variable M dimension Riesenfeld period interpolation
PSPLINE::Pspline.new([_ylist_],[_xlist_],[_n_],[_j_],[3])   

- _ylist_   
[_y0_,...,_ym-1_],...,[_yn-1_,...,_yn+m-2_]   
- _xlist_   
[_x0_,...,_xn_]   
Note) _x0_<,...,<_xi_<,...,<_xn_ must be ascending order.   
- _n_   
number of data points   
- _j_   
degree of the polynominal   

See Example 11.   

PSPLINE::Bspline.new([_xylist_], _n_, _j_, 3)   

- _xylist_   
[_x0_, _y0_,...,_ym-1_],..,[_xn_, _yn_,...,_yn+m-1_]   
Note) _x0_<,...,<_xi_<,...,<_xn_ must be ascending order and _yn_ = _y0_,...,_yn+m-1_ = _ym-1_   
- _n_   
number of data points   
- _j_   
degree of the polynominal   

See Example 12.   

## 3.9 N variable M dimension parametric interpolation
PSPLINE::Pspline.new([_xyzlist_],[_stulist_],[_n1_,...,_nn_],[_j1_,...,_jn_],[0,...,0])   

- _xyzlist_   
[...[_x1_,_y1_,...,_z1_],...],...   
*n1* x ... x *nn* multidimensional array   
- _stulist_   
[_s1_,...,_sn1_],[_t1_,...,_tn2_],...,[_u1_,...,_unn_]   
Note) _s1_<,...,<_sn1_ _t1_<,...,<_tn2_ ... _u1_<,...,<_unn_ must be ascending order.   
- _n1_,...,_nn_   
numerical list of data points   
- _j1_,...,_jn_   
list of degrees of the polynominal   

See Example 13.   

## 3.10 N variable M dimension parametric period interpolation
PSPLINE::Pspline.new([_xyzlist_],[_stulist_],[_n1_,...,_nn_],[_j1_,...,_jn_],[1,...,0])   

- _xyzlist_   
[...[_x1_,_y1_,...,_z1_],...],...   
_n1_ x ... x _nn_ multidimensional array)   
- _stulist_   
[_s0_,...,_sn1_],[_t1_,...,_tn2_],...,[_u1_,...,_unn_]  
Note) _s1_<,...,<_sn1_ _t1_<,...,<_tn2_ ... _u1_<,...,<_unn_ must be ascending order.   
- _n1_,...,_nn_   
numerical list of data points   
- _j1_,...,_jn_   
list of degrees of the polynominal   

See Example 14.   

## 3.11 N variable M dimension Riesenfeld interpolation
PSPLINE::Pspline.new([_xyzlist_],[_stulist_],[_n1_,...,_nn_],[_j1_,...,_jn_],[2,...,2])   

- _xyzlist_   
[...[_x1_,_y1_,...,_z1_],...],...   
_n1_ x ... x _nn_ multidimensional array   
- _stulist_   
[_s1_,...,_sn1_],[_t1_,...,_tn2_],...,[_u1_,...,_unn_]   
Note) _s1_<,...,<_sn1_ _t1_<,...,<_tn2_ ... _u1_<,...,<_unn_ must be ascending order.   
- _n1_,...,_nn_   
numerical list of data points   
- _j1_,...,_jn_   
list of degrees of the polynominal   

See Example 15.   

## 3.12 N variable M dimension Riesenfeld period interpolation
PSPLINE::Pspline.new([_xyzlist_],[_stulist_],[_n1_,...,_nn_],[_j1_,...,_jn_],[3,...,2])   

- _xyzlist_   
[...[_x1_,_y1_,...,_z1_],...],...   
_n1_ x ... x _nn_ multidimensional array   
- _stulist_   
[_s0_,...,_sn1_],[_t1_,...,_tn2_],...,[_u1_,...,_unn_]   
Note) _s1_<,...,<_sn1_ _t1_<,...,<_tn2_ ... _u1_<,...,<_unn_ must be ascending order.   
- _n1_,...,_nn_   
numerical list of data points   
- _j1_,...,_jn_   
list of degrees of the polynominal   

# 4. Calculate interporation
	self[x]	#=> y
	self[x1,...,xi] #=> [y1,...yi]
	
See Examples.   

# 5. Application
## 5.1 Complex Fourier transform
FFT(Fast Fourier Transform) is a discrete periodic function. Therefore I interpolate it.
Class PSPLINE::Cfft has a result of complex FFT, and makes a PSPLINE::Bspline object.   

FFT = PSPLINE::Cfft.new([_plist_])   
or   
FFT = [_plist_].fft_complex_forward

- _plist_   
[_x1,y1_],...,[_xN,yN_]   
Array with a real and an imaginary part yields a complex number.   

Bobject = FFT.spline(_j_)

- _j_   
Degree of the polynominal.(_j_ = 2m-1)   

Bobject is a 1 variable 2 dimension period function, it refers interpolation of FFT.   
A interpolation value is provided by Bobject[t]. (-_N_/2 <= t <= _N_/2 + _N_%2)   

See Example 16.   

## 5.2 Real Fourier transform
Class PSPLINE::Rfft has a result of real FFT, and makes a PSPLINE::Bspline object.   

FFT = PSPLINE::Rfft.new([_xlist_])   
or   
FFT = [_xlist_].fft_real_forward

- _xlist_   
_x1_,...,_xN_   

Bobject = FFT.spline(_j_)

- _j_   
Degree of the polynominal.(_j_ = 2m-1)   

Bobject is a 1 variable 2 dimension period function, it refers interpolation of FFT.   
A interpolation value is provided by Bobject[t]. (-_N_/2 <= t <= _N_/2 + _N_%2)   

See Example 17.   

## 5.3 Line integration
The Bspline object expresses a curve in the M dimension space. Therefore I calculate a line integral along this curve. I assume an integrand f(_x1_,...,_xm_).   
Bobject = PSPLINE::Bspline([_xylist_],_n_,_j_,_s_) is provided.   
Sint = Bobject.line\_integral(_proc_,_xlist_) is the integrated Bspline object.   

- _proc_   
Proc object.   
lambda{|_x1_,...,_xm_| f(_x1_,...,_xm_)}  or  proc{|_x1_,...,_xm_| f(_x1_,...,_xm_)}   
- _xlist_
parameter list [_x1_,...,_xn_] same as _xylist_.   

See Example 18.   

## 5.4 Multiple Bspline
If Bspline B1,B2 is interpolation of function f(x),g(y), I can consider H = B1 \* B2 to be h(x,y) = f(x) * G(y). H is Pspline of 2 variables.   

See Exsample 19.   

## Development

After checking out the repo, run `bin/setup` to install dependencies. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`. To release a new version, update the version number in `version.rb`, and then run `bundle exec rake release`, which will create a git tag for the version, push git commits and tags, and push the `.gem` file to [rubygems.org](https://rubygems.org).

## Contributing
Bug reports and pull requests are welcome on GitHub at https://github.com/vsp2old/pspline.

## Author
Shinji Hayashi (vsp2old) mailto:yatcho@hotmail.co.jp


