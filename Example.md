### Example 1.
```
require 'pspline'
include PSPLINE
Ad = [[-4.0, 1.34095e-3],[-3.6, 2.98189e-3],[-3.2, 6.62420e-3],[-2.8, 1.46827e-2],
	  [-2.4, 3.23838e-2],[-2.0, 7.06508e-2],[-1.6, 1.50527e-1],[-1.2, 3.05020e-1],
	  [-0.8, 5.59055e-1],[-0.4, 8.55639e-1],[ 0.4, 8.55639e-1],[ 0.8, 5.59055e-1],
	  [ 1.2, 3.05020e-1],[ 1.6, 1.50527e-1],[ 2.0, 7.06508e-2],[ 2.4, 3.23838e-2],
	  [ 2.8, 1.46827e-2],[ 3.2, 6.62420e-3],[ 3.6, 2.98189e-3],[ 4.0, 1.34095e-3]]
Jbn = ARGV[0].to_i
Dp = 10
Bs = Bspline.new(Ad, 20, 5)
puts "# Interpolation of the sec2(x) function"
vv = []
Ad.each do |p|
	printf "% .2f % f\n", p[0], p[1]
	vv.push p[0];
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
elsif Jbn > 0	# order of differential
	printf ", Jbn = %d\n", Jbn
elsif Jbn < 0	# order of integration
	printf ", Jsk = %d\n", -Jbn
end
s = Bs.plot(vv, Dp, Jbn) do |a,b|
	printf "% .2f % f\n", a, b[0]
end
```
### Example 2.
```
require 'pspline'
include PSPLINE
n = 7
j = 5
puts "# Interpolation of the Bessel function"
#	Data points
Ad = [ [0.0, 1.0    ],[0.8, 0.84629],[1.6, 0.45540],[2.0, 0.22389],
	   [2.4, 0.00251],[3.2,-0.32019],[4.0,-0.39715], ]
#	Additional data points
C = [ [0.4, 0.96040],[1.2, 0.67113],[2.8,-0.18504],[3.6,-0.39177] ]
Jbn = ARGV[0].to_i
Dp = 10
Bs = Bspline.new(Ad + C, n, j)
vv = []
for i in 0..6
	(p, q) = Ad[i]
	printf "%.2f, % f\n", p, q
	vv.push p
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Bs.plot(vv, Dp, Jbn) do |u, v|
	printf "% .2f % f\n", u, v[0]
end
```
### Example 3.
```
require 'pspline'
include PSPLINE
puts "# Interpolation of the sin(x) function"
XY = [ [0.0],[1.0],[2.0],[3.0],[4.0],[5.0],[6.283185] ]
XY.each do |a|
	a.push Math.sin(a[0])
end
C = [ [0.0, 1.0],[0.0, 0.0],[6.283185, 1.0],[6.283185, 0.0] ]
D = [1, 2, 1, 2]
Jbn = ARGV[0].to_i
Dp = 10
Bs = Bspline.new(XY + C, 7, 5, D);
vv = []
XY.each do |p|
	printf "% f, % f\n", p[0], p[1]
	vv.push p[0]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Bs.plot(vv, 10, Jbn) do |a, b|
	printf "% f % f\n", a, b[0]
end
```
### Example 4.
```
require 'pspline'
include PSPLINE
puts "# Interpolation of the Jacobi function"
XY = [ [ 0.0,    0.0    ],[ 0.5474, 0.5],[ 1.2837, 0.86603],[ 2.7681, 1.0],
	   [ 4.2525, 0.86603],[ 4.9888, 0.5],[ 5.5362, 0.0    ],[ 6.0836,-0.5],
	   [ 6.8199,-0.86603],[ 8.3043,-1.0],[ 9.7887,-0.86603],[10.5250,-0.5],
	   [11.0724, 0.0    ] ]
Jbn = ARGV[0].to_i
Dp = 10
Bs = Bspline.new(XY, 12, 5, 1)
vv = []
XY.each do |p|
	printf "%7.4f, % f\n", p[0], p[1]
	vv.push p[0]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Bs.plot(vv, 10, Jbn) do |u, v|
	printf "%8.5f % f\n", u, v[0]
end
```
### Example 5.
```
require 'pspline'
include PSPLINE
puts "# Parametric spline interpolation"
X = [0,1,2,3,4,5,6,7]
Y = [ [ 1.0, 0.0], [ 0.0, 1.0], [-1.0, 0.0], [ 0.0,-1.0],
	  [ 2.0, 0.0], [ 0.0, 2.0], [-2.0, 0.0], [ 0.0,-2.0] ]
Jbn = ARGV[0].to_i
Dp = 20
Ps = Pspline.new(Y, [X], [8], [2], [0])
Y.each do |p|
	printf "% .2f % .2f\n", p[0], p[1]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
vv = [X]
s = Ps.plot(vv, Dp, [Jbn]) do |a, b|
	c = Ps.sekibun(a[0])
	printf "% .2f % .7f % .7f % .7f % .7f\n", a[0], b[0], b[1], c[0], c[1]
end
```
### Example 6.
```
require 'pspline'
include PSPLINE
puts "# Parametric spline interpolation"
XY = [ [0, 1.0, 0.0], [1, 0.0, 1.0], [2,-1.0, 0.0], [3, 0.0,-1.0],
	   [4, 2.0, 0.0], [5, 0.0, 2.0], [6,-2.0, 0.0], [7, 0.0,-2.0] ]
Jbn = ARGV[0].to_i
Dp = 20
Qs = Bspline.new(XY, 8, 2)
vv = []
XY.each do |p|
	printf "<% .1f % .1f>\n", p[1], p[2]
	vv.push p[0]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Qs.plot(vv, Dp, Jbn) do |a, b|
	c = Qs.sekibun(a);
	printf "% .2f % .7f % .7f % .7f % .7f\n", a, b[0], b[1], c[0], c[1]
end
```
### Example 7.
```
require 'pspline'
include PSPLINE
puts "# parametric period interpolation (Closed curve)"
X = [0, 1, 2, 3, 4, 5, 6, 7, 8]
Y = [ [ 1.0, 0.0],[ 0.707107, 0.707107],[ 0.0, 1.0],[-0.707107, 0.707107],
	  [-1.0, 0.0],[-0.707107,-0.707107],[ 0.0,-1.0],[ 0.707107,-0.707107] ]
Jbn = ARGV[0].to_i
Dp = 8
Qs = Pspline.new(Y, [X], [8], [5], [1])
Y.each do |p|
	printf "% f, % f\n", p[0], p[1]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
vv = [X]
s = Qs.plot(vv, Dp, [Jbn]) do |a, b|
	printf "% .3f % f % f\n", a[0], b[0], b[1]
end
```
### Example 8.
```
require 'pspline'
include PSPLINE
puts "# Parametric period interpolation (Closed curve)"
XY = [ [0, 1.0, 0.0],[1, 0.707107, 0.707107],[2, 0.0, 1.0],[3,-0.707107, 0.707107],
	   [4,-1.0, 0.0],[5,-0.707107,-0.707107],[6, 0.0,-1.0],[7, 0.707107,-0.707107],
	   [8, 1.0, 0.0] ]
Jbn = ARGV[0].to_i
Dp = 8
Qs = Bspline.new(XY, 8, 5, 1)
vv = []
XY.each do |p|
	printf "% f, % f\n", p[1], p[2]
	vv.push p[0]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Qs.plot(vv, Dp, Jbn) do |a, b|
	printf "% .2f % f % f\n", a, b[0], b[1]
end
```
### Example 9.
```
require 'pspline'
include PSPLINE
n   = 7
j   = 2
s   = 2
puts "# Parametric Riesenfeld interpolation"
X = [0, 1, 2, 3, 4, 5, 6]
Y = [ [ 0.0, 0.0],[ 3.0, 0.0],[ 3.0, 1.0],[ 0.5, 2.0],
	  [ 0.5, 6.0],[ 5.0, 6.0],[ 5.0, 9.0] ]
Jbn = ARGV[0].to_i
Dp = 10
Rs = Pspline.new(Y, [X], [n], [j], [s])
Y.each do |p|
	printf "% f, % f\n", p[0], p[1]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
vv = [X]
s = Rs.plot(vv, Dp, [Jbn]) do |a, b|
	printf "% .2f, <% .7f, % .7f>\n", a[0], b[0], b[1]
end
```
### Example 10.
```
require 'pspline'
include PSPLINE
n   = 7
j   = 2
s   = 2
puts "# Parametric Riesenfeld interpolation"
XY = [ [0, 0.0, 0.0],[1, 3.0, 0.0],[2, 3.0, 1.0],[3, 0.5, 2.0],
	   [4, 0.5, 6.0],[5, 5.0, 6.0],[6, 5.0, 9.0] ]
Jbn = ARGV[0].to_i
Dp = 10
Rs = Bspline.new(XY, n, j, s)
vv = []
XY.each do |p|
	printf "% f, % f\n", p[1], p[2]
	vv.push p[0]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Rs.plot(vv, Dp, Jbn) do |a, b|
	printf "% .2f % .7f % .7f\n", a, b[0], b[1]
end
```
### Example 11.
```
require 'pspline'
include PSPLINE
n = 8
j = 3
s = 3
puts "# Parametric Riesenfeld interpolation (Closed curve)"
X = [0, 1, 2, 3, 4, 5, 6, 7, 8]
Y = [ [ 4.0, 0.0],[ 3.0, 3.0],[ 0.0, 4.0],[-3.0, 3.0],
	  [-4.0, 0.0],[-3.0,-3.0],[ 0.0,-4.0],[ 3.0,-3.0] ]
Jbn = ARGV[0].to_i
Dp = 10
Sp = Pspline.new(Y, [X], [n], [j], [s])
Y.each do |p|
	printf "% f, % f\n", p[0], p[1]	
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
vv = [X]
s = Sp.plot(vv, Dp, [Jbn]) do |a, b|
	printf "% .2f, <% .7f, % .7f>\n", a[0], b[0], b[1]
end
```
### Example 12.
```
require 'pspline'
include PSPLINE
puts "# Parametric Riesenfeld interpolation (Closed curve)"
n = 8
j = 3
s = 3
XY = [ [0, 4.0, 0.0],[1, 3.0, 3.0],[2, 0.0, 4.0],[3,-3.0, 3.0],
	   [4,-4.0, 0.0],[5,-3.0,-3.0],[6, 0.0,-4.0],[7, 3.0,-3.0],
	   [8, 4.0, 0.0] ]
Jbn = ARGV[0].to_i
Dp = 10
Sp = Bspline.new(XY, n, j, s)
vv = []
XY.each do |p|
	printf "% f, % f\n", p[1], p[2]
	vv.push p[0]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Sp.plot(vv, Dp, Jbn) do |a, b|
	printf "% .2f % .7f % .7f\n", a, b[0], b[1]
end
```
### Example 13.
```
require 'pspline'
include PSPLINE
nn = [5, 3]
jj = [3, 2]
ss = [0, 0]
puts "# 2 variable 3 dimension parametric spline interpolation"
S = [0, 1, 2, 3, 4]
T = [0, 1, 2]
XYZ = [ [[ 2.0,-1.0,-2.0], [ 2.0,-2.0,-1.0], [ 2.0,-2.0,-3.0]],
		[[ 1.0, 0.0,-1.0], [ 1.0,-1.0, 0.0], [ 1.0,-1.0,-2.0]],
		[[ 0.0, 2.0, 0.0], [ 0.0, 0.0, 2.0], [ 0.0, 0.0,-2.0]],
		[[-1.0, 2.0, 1.0], [-1.0, 1.0, 2.0], [-1.0, 1.0, 0.0]],
		[[-2.0, 3.0, 2.0], [-2.0, 2.0, 3.0], [-2.0, 2.0, 1.0]] ]
Jbn = ARGV[0].to_i
Dp = 10
Ps = Pspline.new(XYZ, [S, T], nn, jj, ss)
for i in 0..4
	for j in 0..2
		printf "%d,%d", S[i], T[j]
		u = XYZ[i][j]
		printf " <% .1f % .1f % .1f>\n", u[0], u[1], u[2]
	end
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
vv = [S, T]
N = Ps.plot(vv, Dp, [Jbn,0]) do |a, b|
	if (a[0] == 0.1)
		printf "% .2f % .2f % f % f % f\n", a[0], a[1], b[0], b[1], b[2]
	end
end
```
### Example 14.
```
require 'pspline'
include PSPLINE
nst = [8, 3]
jst = [5, 2]
sst = [1, 0]
puts "# 2 variable parametric period interpolation (Closed surface)"
S = [0, 1, 2, 3, 4, 5, 6, 7, 8]
T =	[0, 1, 2]
XYZ = [ [[ 1.000000, 0.000000, 0.0],[ 1.000000, 0.000000, 1.0],[ 1.000000, 0.000000, 2.0]],
		[[ 0.707107, 0.707107, 0.0],[ 0.707107, 0.707107, 1.0],[ 0.707107, 0.707107, 2.0]],
		[[ 0.000000, 1.000000, 0.0],[ 0.000000, 1.000000, 1.0],[ 0.000000, 1.000000, 2.0]],
		[[-0.707107, 0.707107, 0.0],[-0.707107, 0.707107, 1.0],[-0.707107, 0.707107, 2.0]],
		[[-1.000000, 0.000000, 0.0],[-1.000000, 0.000000, 1.0],[-1.000000, 0.000000, 2.0]],
		[[-0.707107,-0.707107, 0.0],[-0.707107,-0.707107, 1.0],[-0.707107,-0.707107, 2.0]],
		[[ 0.000000,-1.000000, 0.0],[ 0.000000,-1.000000, 1.0],[ 0.000000,-1.000000, 2.0]],
		[[ 0.707107,-0.707107, 0.0],[ 0.707107,-0.707107, 1.0],[ 0.707107,-0.707107, 2.0]] ]
Jbn = ARGV[0].to_i
Dp = 8
Qs = Pspline.new(XYZ, [S, T], nst, jst, sst)
for i in 0...8
	for j in 0..2
		printf("<%d,%d>", S[i], T[j])
		u = XYZ[i][j]
		printf(" % f % f % f\n", u[0], u[1], u[2])
	end
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
vv = [S, T]
N = Qs.plot(vv, Dp, [Jbn,0]) do |a, b|
	if (a[1] == 0.125)
		printf("%.3f %.3f % f % f % f\n", a[0], a[1], b[0], b[1], b[2])
	end
end
```
### Example 15.
```
require 'pspline'
include PSPLINE
nn = [4, 6]
jj = [3, 2]
ss = [3, 2]
puts "# 2 variable parametric Reisenfeld interpolation"
S = [0, 1, 2, 3, 4]
T = [0, 1, 2, 3, 4, 5]
XYZ = [ [[ 0.0, 5.0, 9.0],[ 0.0, 5.0, 6.0],[ 0.0, 0.5, 6.0],[ 0.0, 0.5, 2.0],[ 0.0, 3.0, 1.0],[ 0.0, 3.0, 0.0]],
		[[ 5.0,-2.5, 6.5],[ 5.0,-2.5, 3.5],[ 0.5,-0.25,5.75],[0.5,-0.25,1.75],[3.0,-1.5,-0.5],[ 3.0,-1.5,-1.5]],
		[[ 0.0,-5.0, 9.0],[ 0.0,-5.0, 6.0],[ 0.0,-0.5, 6.0],[ 0.0,-0.5, 2.0],[ 0.0,-3.0, 1.0],[ 0.0,-3.0, 0.0]],
		[[-5.0, 2.5,11.5],[-5.0, 2.5, 8.5],[-0.5,0.25,6.25],[-0.5,0.25,2.25],[-3.0, 1.5, 2.5],[-3.0, 1.5, 1.5]] ]
Jbn = ARGV[0].to_i
Dp = 8
Rs = Pspline.new(XYZ, [S, T], nn, jj, ss)
for i in 0..3
	for j in 0..5
		printf("<%d,%d>", S[i], T[j])
		u = XYZ[i][j]
		printf(" % .7f % .7f %10.7f\n", u[0], u[1], u[2])
	end
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
vv = [S, T]
N = Rs.plot(vv, Dp, [Jbn,0]) do |a, b|
	if (a[1] == 0.0)
		printf("%.3f %.3f % .7f % .7f %10.7f\n", a[0], a[1], b[0], b[1], b[2])
	end
end
```
### Example 16.
```
require 'pspline'
include PSPLINE
puts "# complex FFT data points"
XY = [ [0, 1],[0, 1],[0, 1],[1, 0,],[1, 0,],[1, 0],[1, 0],[0, 1],[0, 1],[0, 1] ]
fs = XY.fft_complex_forward
fs.real.each {|x| printf("% .2f ", x) }
puts
fs.image.each {|y| printf("% .2f ", y) }
puts
printf " Real:"
-5.upto(5) {|t|
	w = fs[t]
	printf "% .2f ", w[0]
}
puts
printf "Image:"
-5.upto(5) {|t|
	w = fs[t]
	printf "% .2f ", w[1]
}
puts
bs = fs.spline order:1
vv = fs.axis
puts "# Interpolation points"
s = bs.plot(vv, 4) do |a, b|
	printf "% .2f %10.7f %10.7f\n", a, b[0], b[1]
end
st = fs.inverse
printf "["
st.each {|x| printf "% .1f ", x[0]}
printf "]\n["
st.each {|x| printf "% .1f ", x[1]}
puts "]"
```
### Example 17.
```
require 'pspline'
include PSPLINE
printf "# real FFT data points\n"
X = [ 0, 0, 0, 1, 1, 1, 1, 0, 0, 0 ]
fs = X.fft_real_forward
fs.each {|x| printf("% .2f ", x) }
puts
printf " Real:"
-5.upto(5) {|t|
	w = fs[t]
	printf "% .2f ", w[0]
}
puts
printf "Image:"
-5.upto(5) {|t|
	w = fs[t]
	printf "% .2f ", w[1]
}
puts
bs = fs.spline order:3
vv = fs.axis
puts "# Interpolation points"
s = bs.plot(vv, 4) do |a, b|
	printf "% .2f %10.7f %10.7f\n", a, b[0], b[1]
end
st = fs.inverse
printf "["
st.each {|x| printf "% .1f ", x}
puts "]"
```
### Example 18.
```
require 'pspline'
include PSPLINE
puts "# Parametric period interpolation (Closed curve)"
XY = [ [ 0, 1.0, 0.0],[ 1, 0.923880, 0.382683],[ 2, 0.707107, 0.707107],[ 3, 0.382683, 0.923880],
	   [ 4, 0.0, 1.0],[ 5,-0.382683, 0.923880],[ 6,-0.707107, 0.707107],[ 7,-0.923880, 0.382683],
	   [ 8,-1.0, 0.0],[ 9,-0.923880,-0.382683],[10,-0.707107,-0.707107],[11,-0.382683,-0.923880],
	   [12, 0.0,-1.0],[13, 0.382683,-0.923880],[14, 0.707107,-0.707107],[15, 0.923880,-0.382683],
	   [16, 1.0, 0.0] ]
Jbn = ARGV[0].to_i
Dp = 8
Qs = Bspline.new(XY, 16, 9, 1)
vv = []
XY.each do |p|
	printf "% f, % f\n", p[1], p[2]
	vv.push p[0]
end
Sint = Qs.line_integral(lambda{|x,y|Math.sqrt(x*x+y*y)*0.5}, vv)
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Qs.plot(vv, Dp, Jbn) do |a, b|
	printf "% .3f % f % f % f\n", a, b[0], b[1], Sint[a]
end
```
### Example 19.
```
require 'pspline'
include PSPLINE
Ad = [[-4.0, 1.34095e-3],[-3.6, 2.98189e-3],[-3.2, 6.62420e-3],[-2.8, 1.46827e-2],
	  [-2.4, 3.23838e-2],[-2.0, 7.06508e-2],[-1.6, 1.50527e-1],[-1.2, 3.05020e-1],
	  [-0.8, 5.59055e-1],[-0.4, 8.55639e-1],[ 0.4, 8.55639e-1],[ 0.8, 5.59055e-1],
	  [ 1.2, 3.05020e-1],[ 1.6, 1.50527e-1],[ 2.0, 7.06508e-2],[ 2.4, 3.23838e-2],
	  [ 2.8, 1.46827e-2],[ 3.2, 6.62420e-3],[ 3.6, 2.98189e-3],[ 4.0, 1.34095e-3]]
Bd = [[-4.0, -4.0],[-3.6, -3.6],[-3.2, -3.2],[-2.8, -2.8],
	  [-2.4, -2.4],[-2.0, -2.0],[-1.6, -1.6],[-1.2, -1.2],
	  [-0.8, -0.8],[-0.4, -0.4],[ 0.4,  0.4],[ 0.8,  0.8],
	  [ 1.2,  1.2],[ 1.6,  1.6],[ 2.0,  2.0],[ 2.4,  2.4],
	  [ 2.8,  2.8],[ 3.2,  3.2],[ 3.6,  3.6],[ 4.0,  4.0]]
Jbn = ARGV[0].to_i
Dp = 10
As = Bspline.new(Ad, 20, 5)
Bs = Bspline.new(Bd, 20, 2)
Ps = As * Bs
puts "# Interpolation of multiple Bspline function"
vv = []
Ad.each do |p|
	printf "% .2f % f\n", p[0], p[1]
	vv.push p[0];
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
elsif Jbn > 0
	printf ", Jbn = %d\n", Jbn
elsif Jbn < 0
	printf ", Jsk = %d\n", -Jbn
end
s = Ps.plot(vv, Dp, Jbn) do |a,b|
	c = As.sekibun(a[0])
	d = Ps.sekibun(a[0])
	printf "% .2f % f % f % f\n", a[0], b[0], c, d
end
```
