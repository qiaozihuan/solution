### 题意

已知 $a,A,b,B$ 和

$$
\begin{cases}
\begin{aligned}\left\lceil\frac{A}{b}\right\rceil&+[b<a]\le\left\lceil\frac{B}{a}\right\rceil\\\left\lceil\frac{B}{c}\right\rceil&+[c<b]\le\left\lceil\frac{C}{b}\right\rceil\\\left\lceil\frac{C}{a}\right\rceil&+[a<c]\le\left\lceil\frac{A}{c}\right\rceil\\c&\ne a~\text{and}~c\ne b\end{aligned}
\end{cases}
$$

求一组合法的 $c,C$ 或报告无解。

### 做法

由题意，我们可以推出

$$
b(\lceil\frac{B}{c}\rceil+[c<b]-1)<C\le a(\lceil\frac{A}{c}\rceil-[a<c])
$$

- 当 $c\le\max(A,B)$，$c$ 可以整除分块，不过需要注意是上取整而不是下取整，并且 $c\ne a~\text{and}~c\ne b$。

- 当 $\max(A,B)＜c＜a$ 时，式子化简为

$$
b[c＜b]＜C\le a
$$

当 $c\ge b$ 或 $c<b<a$ 时，不等式有解。

容易证明 $c<\max(a,A)$。

### 代码实现
:::success[Code]

```cpp
#include<bits/stdc++.h>
#define div(a,b) (((a)+(b)-1)/(b))
using namespace std;
using ll=long long;
int T;
void solve()
{
	int a,A,b,B;
	cin>>a>>A>>b>>B;
	if(div(A,b)+(b<a)>div(B,a))
	{
		cout<<"-1 -1\n";
		return;
	}
	int M=max(A,B);
	if(a>M)
	{
		if(max(b+1,M+1)<a)
		{
			int c=max(b+1,M+1);
			ll C=(ll)b*div(B,c)+1;
			cout<<c<<" "<<C<<"\n";
			return;
		}
		if(b<a&&b-1>M)
		{
			int c=b-1;
			ll C=(ll)b*div(B,c)+1;
			cout<<c<<" "<<C<<"\n";
			return;
		}
	}
	for(int c=1,nxt=1;c<=M;c=nxt+1)
	{
		nxt=min((A+c-1)/c>1?(A-1)/((A+c-1)/c-1):M,(B+c-1)/c>1?(B-1)/((B+c-1)/c-1):M);
		if(c<=a&&nxt>a) nxt=a;
		if(c<b&&nxt>=b) nxt=b-1;
		while(c==a||c==b) c++;
		if(c>nxt) continue;
		ll C=(ll)b*(div(B,c)+(c<b)-1)+1;
		if(C<=(ll)a*(div(A,c)-(a<c)))
		{
			cout<<c<<" "<<C<<"\n";
			return;
		}
	}
	cout<<"-1 -1\n";
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>T;
	while(T--) solve();
}
```

:::

时间复杂度 $O(T\sqrt{\max(A,B)})$。
