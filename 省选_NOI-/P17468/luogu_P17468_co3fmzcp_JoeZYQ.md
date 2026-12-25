水一发，赛时和队友同时一眼秒了。

~~是洛谷难度贬值了吗，怎么蓝这么简单了。~~
### 思路分析
你考虑把样例的图分成以下九部分。

![](https://cdn.luogu.com.cn/upload/image_hosting/ng4xwxal.webp)

考虑分析重合的点在哪里，由于每行每列的车是唯一的，显然是在四个角的区域范围内。

我们考虑这个做法如何做，先跳一步，考虑知道了边界线之后如何看每个棋子坐标。

你考虑将行和列分开考虑。

对于行坐标，设当前两条边界分别为 $l,r$，整体偏移量为 $a$，那么原来位于第 $x$ 行的车，现在所在的行可以表示为

$$
\operatorname{row}(x)=\max(l,\min(r,x))+a
$$

也就是说，行可以分成三部分：

$$
x\le l,l<x<r,x\ge r
$$

其中两侧区域内的所有车最终都会被压到同一行，中间区域内的车则仍然一一对应。

列坐标同理，设边界为 $u,d$，偏移量为 $b$，则

$$
\operatorname{col}(y)=\max(u,\min(d,y))+b
$$

于是整个棋盘就被划分成这样的如上图的 $3\times3$ 个区域。

由于初始时每行、每列恰好有一辆车，因此中间区域中的车不会发生重合，真正可能产生重合的只有四个角：

$$
\begin{aligned}
p &: x\le l,\ y\le u\\
q &: x\ge r,\ y\le u\\
s &: x\le l,\ y\ge d\\
t &: x\ge r,\ y\ge d
\end{aligned}
$$

同一个角区域中的所有车最终都会来到同一个格子，因此答案就是

$$
\binom p2+\binom q2+\binom s2+\binom t2
$$

接下来考虑如何维护这四个区域中的车数。

由于每次操作只能让车向一个方向移动，所以四条边界只会向内移动，它们的移动次数总共最多是 $n$ 次。

又因为每行、每列初始恰好有一辆车，我们预处理 $px_x,py_y$ 分别表示第 $x$ 行，第 $y$ 列的车的编号。


这样，当某条边界向内移动时，只需要处理新进入该区域的车即可。

例如 $l$ 增大时，新进入左侧区域的车一定来自新增的行，因此可以通过 $px$ 找到它，再根据它的列坐标判断它属于左上角还是左下角。

其余三条边界完全类似。

因为重合的不能再分开，四条边界都是单调移动的，所以每一行、每一列最多只会被处理一次，因此所有边界维护的总复杂度为 $O(n)$。

对了现在填个坑，如何维护边界？

我们只考虑上移，其他三种操作完全同理。

当前车的行坐标可以表示为 $$x'=\max(l,\min(r,x))+a$$，这是显然的。
现在执行上移，所有车的行坐标都减小 $k$。

那么原来区间 $[l,r]$ 实际对应的位置变成 $$[l+a-k,\ r+a-k]$$。

但棋盘最上面是第 $1$ 行，不能小于 $1$，所以新的两个端点实际变成 $$lo=\max(l+a-k,1),hi=\max(r+a-k,1)$$
- 情况一：$lo=hi$

  说明原来的整个区间都被压到了同一行。

  此时所有车的行坐标都相同，所以直接令 $$l=r=0,a=hi$$，于是 $$x'=a=hi$$

- 情况二：$lo<hi$

  此时中间区域仍然存在。

  新的实际中间区间是 $[lo,hi]$，但我们仍然希望用 $$\max(l',\min(r',x))+a'$$ 这种形式表示。

  让新的右端点对应原来的 $r$，于是 $$r'+a'=hi$$。

  并且新的左端点与整体平移量满足 $$l'+a'=lo$$。

  取 $$r'=r$$，就可以得到 $$a'=hi-r,l'=lo-a'=lo-(hi-r)=r-hi+lo$$。

对于 `? k` 查询，直接利用

$$
x_k'=\max(l,\min(r,x_k))+a,
$$

$$
y_k'=\max(u,\min(d,y_k))+b
$$

即可在 $O(1)$ 时间求出答案。

因此整题的时间复杂度为

$$
\boxed{O(n+m)}
$$

空间复杂度为

$$\boxed{O(n)}$$

为什么会有人带 $\log$ 呢？踩踩踩。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define g(x) ((x)*(x-1)/2)
const int N=3e5+5;
int T,n,m,x[N],y[N],px[N],py[N];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n>>m;
		for(int i=1;i<=n;i++){
			cin>>x[i]>>y[i];
			px[x[i]]=i;
			py[y[i]]=i;
		}
		int l=0,r=n,a=0,u=0,d=n,b=0,lo,hi,L=0,R=n+1,U=0,D=n+1,p=0,q=0,s=0,t=0;
		while(m--){
			char o;
			cin>>o;
			if(o=='?'){
				int i;
				cin>>i;
				cout<<max(l,min(r,x[i]))+a<<" "<<max(u,min(d,y[i]))+b<<"\n";
			}
			else if(o=='!'){
				int z=0;
				if(l==r&&u==d)z=g(n);
				else if(l==r)z=g(u)+g(n-d+1);
				else if(u==d)z=g(l)+g(n-r+1);
				else{
					while(U<u){int i=py[++U];if(x[i]<=L)p++;if(x[i]>=R)s++;}
					while(D>d){int i=py[--D];if(x[i]<=L)q++;if(x[i]>=R)t++;}
					while(L<l){int i=px[++L];if(y[i]<=U)p++;if(y[i]>=D)q++;}
					while(R>r){int i=px[--R];if(y[i]<=U)s++;if(y[i]>=D)t++;}
					z=g(p)+g(q)+g(s)+g(t);
				}
				cout<<z<<"\n";
			}
			else{
				int k;
				cin>>k;
				if(o=='U'){
                    lo=max(l+a-k,1LL);
					hi=max(r+a-k,1LL);
					if(lo==hi)l=r=0,a=hi;
					else l=r-hi+lo,a=hi-r;
				}
				if(o=='D'){
					lo=min(l+a+k,n);
					hi=min(r+a+k,n);
					if(lo==hi)l=r=0,a=lo;
					else r=l+hi-lo,a=lo-l;
				}
				if(o=='L'){
					lo=max(u+b-k,1LL);
					hi=max(d+b-k,1LL);
					if(lo==hi)u=d=0,b=hi;
					else u=d-hi+lo,b=hi-d;
				}
				if(o=='R'){
					lo=min(u+b+k,n);
					hi=min(d+b+k,n);
					if(lo==hi)u=d=0,b=lo;
					else d=u+hi-lo,b=lo-u;
				}
			}
		}
	}
	return 0;
}
```
