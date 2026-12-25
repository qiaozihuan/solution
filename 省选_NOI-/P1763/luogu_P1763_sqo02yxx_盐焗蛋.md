## 前话：

刚刚复健，十分生疏。终于遇到了一道做的很舒服的有趣优化题。

上限 $y$ 敲成 $3 \times 10^7$ 就可以过 qoj 加强版。另一个加强版目前 96，但不想再卡了。如果你试试加强版被卡了，代码说明中，可能能提供一些难以发现的错误的提示。

## 思路：

可以使用 IDDFS。本题显然是搜索，但由于分数个数是无限的，dfs 可能会直接进入一个错解出不来，bfs 则会空间超限。我们每次限制 dfs 的深度进行搜索，同时让下一个分数小于当前一个分数，这样既保证深度，又限制了宽度。

那为什么限制了宽度呢？

显然当当前分数相当小时，由于限制了深度，因此后面的分数个数是有限的，而且均小于当前分数，有可能出现不可能达到剩余的分数的情况。所以当前分数分母存在一个取值范围，也就是**宽度**被限制了。

首先朴素 IDDFS，可以得到如下代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
ll fz,fm,lim,now[100],ans[100];
bool flag;
void dfs(const int limit,ll a,ll b,ll last,int dep){
	if(a==1&&b>last){
		now[dep]=b;
		if(flag==0||ans[limit]>b){
			for(int i=1;i<=limit;i++)
				ans[i]=now[i];
		}
		flag=1;return ;
	}
	ll l=max(b/a+1,1ll*now[dep-1]+1);
	ll r=(limit-dep+1)*b/a;
	for(ll i=l;i<r;i++){
		if(a*i-b<0) continue;
		ll d=__gcd(i*a-b,b*i);
		ll ga=(i*a-b)/d,gb=b*i/d;
		if(dep<=limit)
			now[dep]=i,dfs(limit,ga,gb,i,dep+1);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(NULL);cout.tie(NULL);
	//LL!
	cin>>fz>>fm;
	for(lim=1; ;lim++){
		dfs(lim,fz,fm,1,1);
		if(flag){
			for(int i=1;i<=lim;i++) cout<<ans[i]<<" ";
			cout<<"\n";
			return 0;
		}
	}
	return 0;
}
```

补充说明一下：

1. 确定下界 $L$ 时，需满足分数小于剩余分数，以及比前一个分数小；确定上界 $R$ 时，需要满足后面的分数个数乘当前分数大于剩余分数（宽度限制）。

2. 按照题目要求，如果答案符合要求还需要最大分母最小，当前储存答案的 $ans_{limit}$ 如果比搜索到的大，则要手动 copy 一下搜索结果到 $ans$。如果是第一次搜到，可设一个 $flag=0$，当 $flag=0$ 成立时直接 copy 答案，之后调整 $flag=1$。

$Q:$ 如果每次调整限制深度重搜，会不会浪费时间呢？

$A:$ 在 $lim$ 由 $1$ 开始递增时，dfs 搜索树的规模会指数增长，那么前面的所有耗时都难以企及搜索这一层的耗时，我们每次重复搜索的那一部分对用时的影响是无关紧要的。

## 优化：

由于搜索树规模指数增长，我们考虑利用一些数学技巧优化最后两层分数的搜索。

为了方便，令 $a,b$ 互质，我们设出来：

$$\frac{a}{b}=\frac{1}{x}+\frac{1}{y}=\frac{x+y}{xy}$$

$(x<y)$

则存在一个正整数 $k$，满足

$$
\begin{cases}
x+y=ak \\
xy=bk
\end{cases}
$$

消元得到

$$x^2-akx+bk=0$$

由于作为最后两个分母的两个解一定存在且互异，得到

$$\Delta=a^2k^2-4bk>0$$

提出 $k$ 得到

$$k(a^2k-4b)>0$$

即

$$k>\frac{4b}{a^2}$$

同时使用求根公式得到

$$x=\frac{ak-\sqrt{\Delta}}{2},y=\frac{ak+\sqrt{\Delta}}{2}$$

当 $dep=limit-1$，此时为倒数第二层。我们枚举 $k$，下界为 $\lceil{\frac{4b}{a^2}}\rceil$，直到找到一组 $x,y$ 的整数解，或者求得的 $y>10^7$ 退出循环。

优化代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
ll x,fz,fm,lim,now[100],ans[100];
bool flag;
void dfs(const int limit,ll a,ll b,ll last,int dep){
	if(a==1&&b>last){
		now[dep]=b;
		if(flag==0||ans[limit]>b){
			for(int i=1;i<=limit;i++)
				ans[i]=now[i];
		}
		flag=1;return ;
	}
	if(dep==limit-1){
		ll mink=(4*b-1)/a/a+1;
		for(ll k=mink; ;k++){
			ll dta=a*a*k*k-4*b*k;
			ll sq=sqrt(dta),gt=-1;
			if(sq*sq==dta) gt=sq;
			else if((sq-1)*(sq-1)==dta) gt=sq-1;
			else if((sq+1)*(sq+1)==dta) gt=sq+1;
//
			int x=(a*k-gt)/2,y=(a*k+gt)/2;
			if(y>1e7||(flag&&ans[limit]<=y)) break;
//
			if(x==last||gt<=0) continue;
			if((a*k)%2!=gt%2) continue;
			now[dep]=x;now[limit]=y;
			for(int i=1;i<=limit;i++)
				ans[i]=now[i];
			flag=1;
			break;
		}
		return ;
	}
	ll l=max(b/a+1,1ll*now[dep-1]+1);
	ll r=(limit-dep+1)*b/a;
	for(ll i=l;i<r;i++){
		if(a*i-b<0) continue;
		ll d=__gcd(i*a-b,b*i);
		ll ga=(i*a-b)/d,gb=b*i/d;
		if(dep<=limit)
			now[dep]=i,dfs(limit,ga,gb,i,dep+1);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(NULL);cout.tie(NULL);
	//LL!
	cin>>fz>>fm;
	x=__gcd(fz,fm);
	fz/=x;fm/=x;
	for(lim=1; ;lim++){
		dfs(lim,fz,fm,1,1);
		if(flag){
			if(ans[lim]==0) lim--;
			for(int i=1;i<=lim;i++) cout<<ans[i]<<" ";
			cout<<"\n";
			return 0;
		}
	}
	return 0;
}

```

1. 由于浮点误差的原因，验证 $\sqrt{\Delta}$ 是否为整数，处理上验证了临近整数，确保了不会漏掉答案。

2. 本题数据不太严谨，理论上需要特判 $x \ne last$，不过 qoj 上有这个 hack。

3. 推导时我们令 $a,b$ 互质，那么需要注意传参也要满足这一点。输入部分 $fz,fm$，在初始时需要约分。否则你会在非常简单的 `333 999` 等例中得到 `4 12` 之类的诡异的东西。

4. 加强版还需要注意由于宽度限制舍掉了解，导致得到答案是真实答案末尾加 $0$ 的情况。方便起见直接减掉末尾一位即可。

最后，测测你的埃及分数？

[qoj](https://qoj.ac/problem/57)

以及 [这个](https://www.luogu.com.cn/problem/U625275)

The End.
