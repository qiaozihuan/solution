由海伦公式，得三角形面积为：
$$
S=\frac{t}{4}\sqrt{3(t^2-4)}(t>2)
$$
因为 $S$ 为整数，所以 $3(t^2-4)$ 是完全平方数，则令
$$
3(t^2-4)=(3k)^2=9k^2
$$
所以有
$$
t^2-3k^2=4\\
$$
稍微变形
$$
\left(\frac{t}{2}\right)^2-3\left(\frac{k}{2}\right)^2=1
$$
令 $x=\frac{t}{2},y=\frac{k}{2}$，则
$$
x^2-3y^2=1
$$
发现这是[佩尔方程](https://baike.baidu.com/item/%E4%BD%A9%E5%B0%94%E6%96%B9%E7%A8%8B/11029962)，容易找到一组 $t$ 最小的正整数解 $(2,1)$，则有
$$
x_m+\sqrt3y_m=(2+\sqrt3)^m
$$
然后有个共轭变换技巧，可以得到
$$
x_m-\sqrt3y_m=(2-\sqrt3)m
$$
联立可得
$$
x_m=\frac{(2+\sqrt3)^m+(2-\sqrt3)^m}{2}
$$
带回 $t$，得到
$$
t_m=(2+\sqrt3)^m+(2-\sqrt3)^m
$$
完了？不要忘了还有个 $\frac{t}{4}$！

由 $3(t^2-4)=9k^2$，带回 $S$，得
$$
S=\frac{3tk}{4}
$$
再由 $t^2-3k^2=4$，容易得 $t,k$ 均为偶数，则 $tk$ 必为 $4$ 的倍数，所以我们的 $t$ 可以无脑取。
:::info[证明 $t,k$ 均为偶数]
显然有 $t,k$ 同奇偶。

假设 $t,k$ 均为奇数，则
$$
t^2\equiv1\pmod 4\\
k^2\equiv1\pmod 4
$$
则
$$
t^2-3k^2\equiv-2\pmod 4
$$
显然与 $t^2-3k^2=4$ 矛盾，所以 $t,k$ 均为偶数。
:::
这时又有新的问题，如果直接枚举 $m$ 计算 $(2+\sqrt3)^m+(2-\sqrt3)^m$，会有精度问题，如何解决？

令 $a=2+\sqrt3,b=2-\sqrt3$，则
$$
t_m=a^m+b^m
$$
则
$$
\begin{aligned}
t_{m+2}&=a^{m+2}+b^{m+2}\\
&=(a+b)(a^{m+1}+b^{m+1})-ab(a^m+b^m)\\
&=(a+b)t_{m+1}-abt_m
\end{aligned}
$$
因为 $a=2+\sqrt3,b=2-\sqrt3$，则
$$
a+b=4,ab=1
$$
则
$$
t_{m+2}=4t_{m+1}-t_m
$$
递推式得到，又知道 $t_0=2,t_1=4$，递推算 $t_{m}$ 即可。
:::success[Code]
```
#include<bits/stdc++.h>
#define int __int128
#define endl '\n'
using namespace std;
const int maxn=1e5+10;
void write_(int x){
	if(!x)return;
	write_(x/10);
	putchar(x%10+'0');
}
void write(int x){
	if(!x)putchar('0');
	else{
		if(x<0) putchar('-'),x=-x;
		write_(x);
	}
}
inline int read(){
	int x=0,y=0;char c;
	while(!isdigit(c))y|=c=='-',c=getchar();
	while(isdigit(c))x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return y?-x:x;
}
int n;
int f1,f2,f3;
signed main(){
	int t=read();
	while(t--){
		int n=read();
		f1=2; f2=4;
		if(f2>=n) write(f2),putchar('\n');
		else{
			while(1){
				f3=4*f2-f1;
				f1=f2; f2=f3;
				if(f3>=n) break;
			}
			write(f3),putchar('\n');
		}
	}
 	return 0;
}
```
:::
时间复杂度应该是 $O(t\log_{2+\sqrt3}n)$ 的，好像还能矩阵加速？

>谁よりも 何よりも
>
>君だけを守りたい
>
>いつまでもどこまでも
>
>君だけを守りたい
