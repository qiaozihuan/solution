Upd：增加测试点最大次数小于 $350$ 次做法，修了个小锅。

## 思路

思路来自 [block_in_mc](https://www.luogu.com.cn/user/555825)，笔者进行证明其正确性。

发现两个数同时除以 $x$ 不造成影响。

- $a,b$ 均为偶数，同时除以 $2$。两者均减半。
- $a,b$ 一奇一偶。不妨设 $2 | b$，则将 $a$ 乘 $2$，变为两个均为偶数的情况。则 $a$ 不变，$b$ 减半。
- $a,b$ 均为奇数。不妨设 $a<b$，则将 $b$ 变为 $a+b$，将 $a$ 变为 $2a$，转化为均为偶数情况。发现每次 $b-a$ 减半，经过 $\log (b-a)$ 次之后 $a,b$ 若相等，则结束。否则变为 $b=a+1$，转化为情况二。

前两种情况都会使至少一个数减半，第三种情况使用 $\log V$ 次转化为第二种情况。因为有两个数且操作三会操作两次，所以总次数上界为 $4\times \log^2 V$。

但是发现这个上界太过宽泛，发现操作三中 $b-a$ 的总和一定不会超过值域，所以相当于将值域分成若干段，设每一段长度为 $l_i$，总共有 $n$ 段，最坏情况下次数为：$\sum_{i=1}^n (2\log l_i + 1)$，发现每次进行操作三之后 $a,b$ 差 $\le 1$，而操作二会使其中一个数减半，所以最多只有 $\log V$ 段。则根据均衡不等式，$\forall i, l_i=\dfrac{V}{\log V}$ 时次数取得最大值。则次数最大为 $\log V + 2\log^2 V - 2\log V \log \log V$，发现仍然大于要求次数，继续寻找更紧凑的上界。

发现每次在操作二之后再次进行操作三的时候，$a,b$ 之间一个数是另外一个数的两倍。所以上文所述的 $l_i$ 不能平分 $V$，每次差应该是减半的，故最坏次数应该是开始需要进行操作三到 $2^{\log V}$，需要 $\log V$ 次，然后变成操作二和操作三交替，最后进行操作二，即：

$$\begin{aligned} &2 \log V +\sum_{i=1}^{\log V} (1+2\log \dfrac{V}{2^i})+1+eps\\=&2 \log V +1+\log V+\log V (\log V-1)+eps\\=&\log^2 V+2\log V +1+eps\\=&3600+eps \end{aligned}$$

$eps$ 是因为涉及向上向下舍入可能有精度误差。

## Code1

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define INT_MAX (int)(1e18)

int n;

inline int read(){
	int t=0,f=1;
	register char c=getchar();
	while(c<'0'||c>'9') f=(c=='-')?(-1):(f),c=getchar();
	while(c>='0'&&c<='9') t=(t<<3)+(t<<1)+(c^48),c=getchar();
	return t*f;
}

#define pr pair<char,char>

vector<pr> ans;

void out(){
	cout<<ans.size()<<"\n";
	for(pr i:ans) cout<<i.first<<"+="<<i.second<<"\n";
} 

void solve(int x,int y){
	if(x==y){out();return;}
	if(!(x&1)&&!(y&1)) solve(x>>1,y>>1);
	else if(!(x&1)){
		ans.push_back({'B','B'});
		solve(x,y<<1);
	}else if(!(y&1)){
		ans.push_back({'A','A'});
		solve(x<<1,y);
	}else if(x<y){
		ans.push_back({'B','A'});
		ans.push_back({'A','A'});
		solve(x<<1,x+y);
	}else{
		ans.push_back({'A','B'});
		ans.push_back({'B','B'});
		solve(x+y,y<<1);
	}
}

signed main(){
	int x=read(),y=read();
	solve(x,y);
	return 0;
}

```

## 更好的做法

我们采用启发式搜索类似思想，将上文做法作为估价函数，每一步采用四种操作中前瞻步数最小的一个操作。

当然，你的决策也影响你的步数。例如可以只在 $x,y$ 均为奇数的时候考察四种操作，找到前瞻步数最小的一个。

当前，你的估价函数可以嵌套，例如将估价函数设置成刚才的做法。但是需要注意的时，若嵌套了 $x$ 层，则复杂度为 $O(ans^x)$。

目前笔者比较了五种决策，各有优劣，其中，嵌套两层的估价函数偏序了其他三个决策，几乎偏序第四个决策，第五个点仅用了 $306$ 步。

目前不会证明，因为类似这种设置估价函数的搜索的证明都非常困难。这里只是给出这种做法作为参考。

时间复杂度 $O(ans^x)$，$x$ 取决估价函数的嵌套层数。

## One Of Decisions

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int __int128
#define INT_MAX (int)(1e18)

int n;

inline int read(){
	int t=0,f=1;
	register char c=getchar();
	while(c<'0'||c>'9') f=(c=='-')?(-1):(f),c=getchar();
	while(c>='0'&&c<='9') t=(t<<3)+(t<<1)+(c^48),c=getchar();
	return t*f;
}

int ans1;

void Solve1(int x,int y){
	if(x==y) return;
	if(!(x&1)&&!(y&1)) Solve1(x>>1,y>>1);
	else if(!(x&1)){
		ans1++;
		Solve1(x,y<<1);
	}else if(!(y&1)){
		ans1++;
		Solve1(x<<1,y);
	}else if(x<y){
		ans1+=2;
		Solve1(x<<1,x+y);
	}else{
		ans1+=2;
		Solve1(x+y,y<<1);
	}
}

int Solve(int x,int y){
	ans1=0;
	Solve1(x,y);
	return ans1;
}

int ans2;

void solve1(int x,int y){
	if(x==y) return;
	if(!(x&1)&&!(y&1)) solve1(x>>1,y>>1);
	else{
		int p1=Solve(x<<1,y),p2=Solve(x+y,y);
		int p3=Solve(x,y<<1),p4=Solve(x,y+x);
		ans2++;
		if(p1<=p2&&p1<=p3&&p1<=p4){
			solve1(x<<1,y);
		}else if(p2<=p1&&p2<=p3&&p2<=p4){
			solve1(x+y,y);
		}else if(p3<=p2&&p3<=p1&&p3<=p4){
			solve1(x,y<<1);
		}else{
			solve1(x,y+x);
		}
	}
}

int solve(int x,int y){
	ans2=0;
	solve1(x,y);
	return ans2;
}

#define pr pair<char,char>

vector<pr> ans;

void out(){
	cout<<ans.size()<<"\n";
	for(pr i:ans) cout<<i.first<<"+="<<i.second<<"\n";
} 

void SOLVE(int x,int y){
	if(x==y){out();return;}
	if(!(x&1)&&!(y&1)) SOLVE(x>>1,y>>1);
	else{
		int p1=solve(x<<1,y),p2=solve(x+y,y);
		int p3=solve(x,y<<1),p4=solve(x,y+x);
		if(p1<=p2&&p1<=p3&&p1<=p4){
			ans.push_back({'A','A'});
			SOLVE(x<<1,y);
		}else if(p2<=p1&&p2<=p3&&p2<=p4){
			ans.push_back({'A','B'});
			SOLVE(x+y,y);
		}else if(p3<=p2&&p3<=p1&&p3<=p4){
			ans.push_back({'B','B'});
			SOLVE(x,y<<1);
		}else{
			ans.push_back({'B','A'});
			SOLVE(x,y+x);
		}
	}
}

signed main(){
	int x=read(),y=read();
	SOLVE(x,y);
	return 0;
}

```
