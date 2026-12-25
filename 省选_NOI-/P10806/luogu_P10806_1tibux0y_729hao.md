[**题目传送门**](https://www.luogu.com.cn/problem/P10806)

~~荣获最劣解。~~ 做法相较于其他题解略显复杂，慎看。

---

## Part 1 思路
首先二分答案 $k$。考虑如何 check，于是不难想到 DP。

首先先想如何暴力 check，不难想到有如下的 $O(NM)$ 做法：

令 $dp_{i,j}$ 表示是否存在一种方案，使得只考虑前 $i$ 个洒水器，最靠左的没被洒到的花为第 $j$ 朵；令 $N(x)$ 表示坐标 $\ge x$ 的最靠左的花编号，**注意不是题目中的 $N$**。

这是一个**可行性 DP**，每个 DP 值都只有 $0$ 和 $1$ 两种情况。答案显然是 $dp_{N,M+1}$。

转移的时候考虑 $dp_{i-1,j}$ 会对 $dp_i$ 造成哪些影响，分 $3$ 种情况：

### 1. $f_j>s_i$

如果我们决定将 $i$ 往左洒，那么一定洒不到第 $j$ 朵花，故有 $dp_{i,j} \gets dp_{i-1,j}$。

如果我们决定往右洒，此时显然有 $dp_{i,\max(N(s_i+k+1),j)} \gets dp_{i-1,j}$。

### 2. $f_j=s_i$
注意到无论向哪个方向洒都会洒到第 $j$ 朵花。

显然往左洒有 $dp_{i,N(s_i+1)} \gets dp_{i-1,j}$。

往右洒有 $dp_{i,N(s_i+k+1)} \gets dp_{i-1,j}$。

### 3. $f_j<s_i$
重头戏来了。

往右洒很简单，肯定洒不到第 $j$ 朵，有 $dp_{i,j} \gets dp_{i-1,j}$。

那向左呢？

如果 $f_j<s_i-k$，那确实洒不到 $j$，跟上面一样。

如果 $f_j>s_i-k$，这个时候因为我们并不知道第 $i-1$ 个洒水器是怎么洒的，就又要分讨了：

#### （1） $f_j<s_{i-1}$
即上一个洒水器一定是向右洒的。

> 有人可能会问：万一上一个确实是向左洒的，只是洒不到呢？
> 
> 显然，这种情况只有当 $f_j<s_{i-1}-k$ 的时候成立，但是由于我们讨论的前提是 $f_j>s_i-k$，且一定有 $s_i-k \ge s_{i-1}-k$，故这种情况不存在。

那么就有 $dp_{i,N(\max(s_{i-1}+k+1,s_i+1))} \gets dp_{i-1,j}$。

#### （2） $s_{i-1}<f_j \le s_{i-1}+k$
即上一个洒水器一定是向左洒的。

那么就有 $dp_{i,N(s_i+1)} \gets dp_{i-1,j}$。

#### （3） $f_j>s_{i-1}+k$
这个时候上一个洒水器向左向右已经不重要了。

那么就有 $dp_{i,N(s_i+1)} \gets dp_{i-1,j}$。

---
综上，分讨完毕。

容易发现单次转移是 $O(1)$ 的，于是就有了 $O(NM\log V)$ 的做法。

## Part 2 优化
如何优化？

不妨把上面的转移列成一张表，表示 $dp_{i-1,j}$ 可能对 $dp_i$ 的哪些位置造成影响。（图有点小，建议单开一个窗口看）  
![](https://cdn.luogu.com.cn/upload/image_hosting/7d0gyhvb.png)

观察这张表，我们发现除了 $f_j=s_i$ 的情况，其余都一定存在一种方案使得 $dp_{i-1,j}$ 可以转移到 $dp_{i,j}$。

接着观察，我们发现对于左边五种情况，要么从 $j$ 转移到 $j$，要么和 $j$ 没关系。

然后我们发现如果把最右边这种情况拆成 $N(s_i+k+1) < j$ 和 $N(s_i+k+1) \ge j$ 两种。这样，所有情况都变成了“要么从 $j$ 转移到 $j$，要么和 $j$ 没关系”。

稍微思考我们可以发现，对于所有满足 $dp_{i-1,j}=1$ 的 $j$，一定有 $N(s_i+k+1) \ge j$，因为 $s_{i-1}+k \le s_i+k$。

于是最后一种情况就变成了：


|$f_j>s_i$|
|:-:|
|$j$|
|$N(s_i+k+1)$|

于是你可以随便拿一个什么数据结构维护一下，转移的时候看对应的区间是否**不全为 $0$**，如果是的话就更新。对于 $f_j=s_i$ 的情况特殊处理一下就行。

然后你就会 $O(N\log M \log V)$ 求 $K$ 了。接下来考虑怎么求方案。

因为根据上面的表，你可以知道每一种转移分别对应第 $i$ 个洒水器的哪一种朝向，所以本质上就是在求 $dp_{N,M+1}$ 是由谁转移过来的，然后这个值又是由谁转移过来的……以此类推。

但是我们有上面这张表啊！根据上面的表，你很容易得到 $dp_{i,j}$ 是由哪个区间转移的，那么从这个区间里随便找一个值为 $1$ 的都可以当它的前驱。

于是随便拿一个什么数据结构维护一下，做完了。

## AC code
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace cs{
	#define LL long long
	#define fir first
	#define sec second
	typedef pair<int,int> PII;
	const int N=1e5;
	const int INF=1e9;
	int n,m,s[N+5],f[N+5],ansf[N+5];
	int Next(int c){return lower_bound(f+1,f+m+1,c)-f;}
	int b[N+5][7];
	int BIt[N+5],dp[N+5];
	struct Segment{
		int l,r;
		int sum,mi;//mi：区间内第一个值为1的位置
		void init(int L,int R){
			l=L;r=R;
			sum=0;mi=0;
		}
	}Tree[4*N+5];
	void Pushup(int id){
		Tree[id].sum=Tree[id<<1].sum+Tree[id<<1|1].sum;
		if(Tree[id<<1].mi) Tree[id].mi=Tree[id<<1].mi;
		else Tree[id].mi=Tree[id<<1|1].mi;
	}
	void Build(int id,int L,int R){
		Tree[id].init(L,R);
		if(L==R) return;
		int mid=L+R>>1;
		Build(id<<1,L,mid);
		Build(id<<1|1,mid+1,R);
	}
	void Modify(int id,int x,int d){
		if(Tree[id].l==Tree[id].r){
			if(Tree[id].sum!=d) Tree[id].sum=d;
			if(Tree[id].sum!=0) Tree[id].mi=Tree[id].l;
			return;
		}
		if(Tree[id<<1].r>=x) Modify(id<<1,x,d);
		else Modify(id<<1|1,x,d);
		Pushup(id);
	}
	int Query(int id,int L,int R){
		if(Tree[id].l>R||Tree[id].r<L) return 0;
		if(Tree[id].l>=L&&Tree[id].r<=R) return Tree[id].mi;
		int rtn=Query(id<<1,L,R);
		if(rtn) return rtn;
		return Query(id<<1|1,L,R);
	}
	void init(){
		Build(1,1,m+1);
	}
	void Set(int x,int d){//把 dp[i][x] 赋值为 d
		Modify(1,x,d);
	}
	void h1(int l,int r,int& t){//把区间内第一个值赋值给t
		if(l>r||t!=0) return;
		t=Query(1,l,r);
	}
	bool check(int k){
		init();
		Set(1,1);
		int pos;
		for(int i=1;i<=n;i++){
			b[i][0]=b[i][1]=b[i][2]=b[i][3]=b[i][4]=b[i][5]=b[i][6]=0;
            //其中b[3]表示是否有f[j]=s[i]，其余六个变量分别对应表中六种j不转移到j的情况，是从哪里转移来的
			h1(Next(s[i]-k),Next(s[i-1])-1,b[i][0]);
			h1(Next(max(s[i-1]+1,s[i]-k)),Next(min(s[i-1]+k+1,s[i]))-1,b[i][1]);
			h1(Next(max(s[i-1]+k+1,s[i]-k)),Next(s[i])-1,b[i][2]);
			pos=Next(s[i]);
			if(f[pos]==s[i]){
				b[i][3]=1;
				h1(pos,pos,b[i][4]);
				h1(pos,pos,b[i][5]);
			}
			h1(Next(s[i]+1),m+1,b[i][6]);
			if(b[i][3]) Set(pos,0);
			if(b[i][0]) Set(Next(max(s[i-1]+k+1,s[i]+1)),1);
			if(b[i][1]) Set(Next(s[i]+1),1);
			if(b[i][2]) Set(Next(s[i]+1),1);
			if(b[i][4]) Set(Next(s[i]+1),1);
			if(b[i][5]) Set(Next(s[i]+k+1),1);
			if(b[i][6]) Set(Next(s[i]+k+1),1);
		}
		int rtn=0;
		h1(m+1,m+1,rtn);
		if(rtn==0) return false;
		int nowj=m+1;
		for(int i=n;i>=1;i--){//不停找前驱求方案
			if(b[i][6]&&nowj==Next(s[i]+k+1)){
				nowj=b[i][6];
				ansf[i]=1;
				continue;
			}
			if(b[i][5]&&nowj==Next(s[i]+k+1)){
				nowj=b[i][5];
				ansf[i]=1;
				continue;
			}
			if(b[i][4]&&nowj==Next(s[i]+1)){
				nowj=b[i][4];
				ansf[i]=0;
				continue;
			}
			if(b[i][2]&&nowj==Next(s[i]+1)){
				nowj=b[i][2];
				ansf[i]=0;
				continue;
			}
			if(b[i][1]&&nowj==Next(s[i]+1)){
				nowj=b[i][1];
				ansf[i]=0;
				continue;
			}
			if(b[i][0]&&nowj==Next(max(s[i-1]+k+1,s[i]+1))){
				nowj=b[i][0];
				ansf[i]=0;
				continue;
			}
			if(f[nowj]>s[i]) ansf[i]=0;
			else ansf[i]=1;
		}
		return true;
	}
	int main(){
		ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
		cin>>n>>m;
		s[0]=-INF-1;
		for(int i=1;i<=n;i++){
			cin>>s[i];
		}
		for(int i=1;i<=m;i++){
			cin>>f[i];
		}
		int l=0,r=INF,mid,ans=-1;
		while(l<=r){//二分答案
			mid=l+r>>1;
			if(check(mid)){
				r=mid-1;
				ans=mid;
			}
			else l=mid+1;
		}
		cout<<ans<<"\n";
		if(ans==-1) return 0;
		for(int i=1;i<=n;i++){
			if(ansf[i]) cout<<"R";
			else cout<<"L";
		}
		return 0;
	}
}
int main(){
	cs::main();
	return 0;
}
/*
input:
7 2
15 18 20 31 44 61 83 
48 68
output:7
input:
8 8
4 38 41 48 50 56 66 82 
2 6 9 24 29 72 79 85
output:32
*/
```
注：如上的代码因为常数过于巨大需要卡常才能在洛谷上通过。

时间复杂度 $O(N \log M \log V)$，空间复杂度 $O(N+M)$。
