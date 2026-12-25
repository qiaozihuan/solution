太厉害了这个题。

首先，很容易因式分解得到 $M = (ap+bq+cr-ds)^2 + (-aq+bp+cs+dr)^2$。

接下来，设 $A = a+bi$、$B=c+di$，$x=p-qi$、$y=r+si$，则 $Ax+By = (ap+bq+cr-ds) + (-aq+bp+cs+dr)i$（非常深刻，目前我不清楚这一步在更高的视角下是否很有道理），即最小化 $|Ax+By|$。

考虑 $Ax$ 再复平面上的集合。相当于 $A$ 和 $Ai$ 这两个向量做整系数线性组合，得到的是一个网格。我们需要求出两个网格的笛卡尔积中模长的最小值。

容易发现，$S(A) \times S(B)$ 和 $S(A) \times S(B-A)$ 完全相同。所以设 $f(A,B)$ 表示 $\min_{x,y \in \mathbb Z[i]}|Ax+By|$，则 $f(A,B) = f(A,B-A)=f(A,B-iA)=f(A,B-zA)$，这不禁让人想到 exgcd。

一般的 exgcd 干了什么？一般的 exgcd 通过带余除法使得某一个数的模长（绝对值）砍半，这里能不能让 $B-zA$ 的绝对值发生一些变化呢（设 $|B| \ge |A|$？）

考虑复平面上，$B$ 被卡在 $xA(x \in \mathbb Z[i])$ 构成的一个正方形内。$B-zA$ 这个向量，对应的是 $B$ 与网格顶点的连线。我们知道，正方形内一点到四个顶点距离最小值，不超过 $\frac{\sqrt 2}{2} a$（其中 $a$ 是边长）！也就是可以控制 $|B-zA| \le \frac{\sqrt 2}{2} |A|$，这样总复杂度就是 $O(\log V)$ 的了！

最后，怎么控制 $B-zA$ 呢？只需要计算 $B$ 在 $A$ 上和 $Ai$ 上的投影！使用高中数学知识容易解决。

放一份丑陋的代码：

```cpp
#include<bits/stdc++.h>
#define int long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
int a,b,c,d;
struct Complex {int a,b;};
Complex operator *(Complex A,Complex B) {
	return {A.a*B.a-A.b*B.b,A.a*B.b+A.b*B.a};
}
Complex operator +(Complex A,Complex B) {
	return {A.a+B.a,A.b+B.b};
}
Complex operator -(Complex A,Complex B) {
	return {A.a-B.a,A.b-B.b};
}
int operator ^(Complex A,Complex B) {
	return A.a*B.a+A.b*B.b;
}
pair<Complex,Complex> exgcd(Complex A,Complex B) {
	if(A.a==0&&A.b==0) return {{0,0},{1,0}};
	Complex Ah={-A.b,A.a};
	double dx=1.0*(A^B)/(A^A),dy=1.0*(Ah^B)/(Ah^Ah);
	Complex mul={round(dx),round(dy)};
	auto pr=exgcd(B-A*mul,A);
	return {pr.second-mul*pr.first,pr.first};
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>a>>b>>c>>d;
	auto pr=exgcd({a,b},{c,d});
	cout<<pr.first.a<<' '<<-pr.first.b<<' '<<pr.second.a<<' '<<pr.second.b<<' '<<__gcd(__gcd(a*a+b*b,c*c+d*d),2*__gcd(abs(a*c+b*d),abs(b*c-a*d)));
	return 0;
}
```
