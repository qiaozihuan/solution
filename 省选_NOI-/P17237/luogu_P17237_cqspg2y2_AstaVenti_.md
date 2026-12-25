# $a+b$

余弦的和角公式：$\cos(a+b)=\cos a\cos b-\sin a\sin b$。

因此 $\displaystyle{\cos(a+b)=\cos a\cos b\left(1-\frac{\sin a\sin b}{\cos a\cos b}\right)=\cos a\cos b(1-\tan a\tan b)}$。

半角公式：$\displaystyle{\sin^2\left(\frac{x}{2}\right)=\frac{1-\cos x}{2}}$。

令 $x=\arccos \alpha$，可得 $\displaystyle{\sin^2\left(\frac{\arccos \alpha}{2}\right)=\frac{1-\alpha}{2}}$，即 $\displaystyle{1-\alpha=2\sin^2\left(\frac{\arccos \alpha}{2}\right)}$。

令 $\alpha=\tan a\tan b$，可得 $\displaystyle{1-\tan a\tan b=2\sin^2\left(\frac{\arccos(\tan a\tan b)}{2}\right)}$。

于是 $\displaystyle{\cos(a+b)=2\cos a\cos b \sin^2\left(\frac{\arccos(\tan a\tan b)}{2}\right)}$。

即 $\displaystyle{a+b=\arccos\left(2\cos a\cos b \sin^2\left(\frac{\arccos(\tan a\tan b)}{2}\right)\right)}$。

# $a\times b$

积化和差公式：$\cos(\alpha+\beta)+\cos(\alpha-\beta)=2\cos\alpha\cos\beta$。

令 $\alpha=\arccos a,\beta=\arccos b$，原式化为 $\displaystyle{ab=\frac12\left(\cos(\arccos a+\arccos b)+\cos(\arccos a-\arccos b)\right)}$

我们发现式子中的减号和 $\frac12$ 不能直接求出。

由诱导公式 $\displaystyle{\cos(x+\frac{\pi}2)=-\sin x}$ 可得 $\displaystyle{-x=\arcsin(-\sin x)=\arcsin(\cos(x+\frac\pi2))}$。

有了这个式子，我们就可以求出 $2ab$ 的值了。

又因为正切和余切互为倒数，设 $t=\displaystyle{\cot(\arctan (2ab))=\frac1{2ab}}$，接下来我们再使用一次加法节点，得到 $\displaystyle{2t=\frac{1}{ab}}$，于是 $\cot(\arctan (2t))=ab$。

# $\textbf{Code}$

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll T;
int main(){
	cin>>T;
	if(T==1){
		puts("15");
		puts("3 1 tan");//3=tan(a)
		puts("3 2 tan");//4=tan(b)
		puts("2 3 4");//5=tan(a)tan(b)
		puts("3 5 acos");//6=acos(tan(a)tan(b))
		puts("0 0.5");//7=0.5
		puts("2 6 7");//8=acos(tan(a)tan(b))/2
		puts("3 8 sin");//9=sin(acos(tan(a)tan(b))/2)
		puts("2 9 9");//10=sin^2(acos(tan(a)tan(b))/2)
		puts("0 2");//11=2
		puts("3 1 cos");//12=cos(a)
		puts("3 2 cos");//13=cos(b)
		puts("2 11 12");//14=2cos(a)
		puts("2 13 14");//15=2cos(a)cos(b)
		puts("2 10 15");//16=2cos(a)cos(b)sin^2(acos(tan(a)tan(b))/2)
		puts("3 16 acos");//17=a+b
	}
	if(T==2){
		puts("16");
		puts("3 2 acos");//3=acos(b)
		puts("0 1.5707963267949");//4=π/2
		puts("1 3 4");//5=acos(b)+π/2
		puts("3 5 cos");//6=cos(acos(b)+π/2)=-sin(acos(b))
		puts("3 6 asin");//7=asin(-sin(acos(b)))=-acos(b)
		puts("3 1 acos");//8=acos(a)
		puts("1 7 8");//9=acos(a)-acos(b)
		puts("3 9 cos");//10=cos(acos(a)-acos(b))
		puts("1 3 8");//11=acos(a)+acos(b)
		puts("3 11 cos");//12=cos(acos(a)+acos(b))
		puts("1 10 12");//13=cos(acos(a)-acos(b))+cos(acos(a)+acos(b))=2ab
		puts("3 13 atan");//14=atan(2ab)
		puts("3 14 cot");//15=cot(atan(2ab))=1/2ab
		puts("1 15 15");//16=1/2ab+1/2ab=1/ab
		puts("3 16 atan");//17
		puts("3 17 cot");//18=ab	
	}
	
}
```
