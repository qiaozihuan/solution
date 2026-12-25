第一反应是找次大值，但这是错的。考虑寻找最大值可能成为答案的区间，因为次大值本质上是原序列某个子区间的最大值。

先找出全局最大值 $a_x=mx$，显然 $mx$ 不能成为答案，也不会被删除。并且 $mx$ 会把数列分为两部分。

称 $[1,x)$ 为左侧序列，$(x,n]$ 为右侧序列。

只对左侧序列讨论，右侧序列与左侧序列类似。

考虑左侧序列的最大值 $a_i$ 能否成为答案，为了验证这件事，首先要观察一些删除数的性质：

- 对于序列的子串 $a_{l\sim r}$，满足 $a_p(l\leq p\leq r)$ 是最小值且 $a_q(l\leq q\leq r)$ 是最大值，那么一定可以把该子序列删到只剩 $a_p$ 和 $a_q$。证明显然。
- 对于序列的子串 $a_{l\sim r}$，满足 $a_p(l\leq p\leq r)$ 是最小值且 $a_q(l\leq q\leq r)$ 是最大值，如果最后只能保留两个数字，那么这两个数字一定是 $a_p$ 和 $a_q$。证明显然。

为了方便讨论，我们记 $a_y$ 为 $[1,x)$ 的最小值，$a_z$ 为 $(x,n]$ 的最小值。

根据性质，为了保留 $a_i$，我们**可以且必须**先把序列删到只剩下 $a_{i/y},a_{y/i},(a_r),a_x,a_z$，因为 $[y,x]$ 最多保留两个，$[x,n]$ 最多保留两个。注意 $i,y$ 顺序不确定（$a_r$ 的定义将在 $y<i$ 的讨论中解释）。

如果 $y<i$，即 $a_y,a_i,a_r,a_x,a_z$，$a_r$ 表示 $[i,x]$ 的最小值，那么如果 $a_z>a_r$，$a_i$ 可以成为答案，操作步骤为 $y,i,r,x,z\to y,i,r,x\to i,r,x 或 y,i,x$（这里用下标代替值简写）；否则为了保留 $a_i$， $a_r$ 一定会被删除，$a_r$ 被删除后无论下一步如何操作都会删掉 $a_i$。

如果 $y>i$，即 $a_i,a_y,a_x,a_z$，删掉 $a_y,a_x,a_z$ 的中位数即可。

因此 $a_i$ 能成为答案的充要条件是 $y>i$。

我们发现 $y$ 把左侧区间又分为了两部分，我们记 $[1,y)$ 的最大值为 $a_p$，$(y,x)$ 的最大值为 $a_q$。

那么 $a_p$ 一定可以作为答案，当 $a_q<a_z$ 时 $a_q$ 也可以成为答案。

特判 $a_y,a_z$，这两个数的较大值也能成为答案。

右侧是一样的，需要实现的功能是静态 RMQ，使用 ST 表即可。

**但是**，经过对拍，我们发现刚刚推理有误。Hack：`1 4 2 5 6 3`，答案为 $4$。

原因是，$(y,x)$ 中可能存在一个数，满足这个数能作为答案但不是 $(x,y)$ 的最大值。

因此正确做法是找出最靠右的 $w$，满足 $a_w<a_z$，然后用 $(y,w)$ 的最大值更新答案。

搞一个单调栈单独维护这个东西。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
unsigned seed, A, B, C;

inline unsigned rnd() {
	seed = A * seed * seed + B * seed + C;
	seed = seed ^ (seed << 27);
	seed = seed ^ (seed >> 19);
	return seed;
}

inline std::pair<int, int> gen() {
	int l, r;
	do {
		l = rnd() % n + 1;
		r = rnd() % n + 1;
	} while (abs(l - r) < 2);
	if (l > r) {
		std::swap(l, r);
	}
	return std::make_pair(l, r);
}
int p[1000005];
int stmx[1000005][21];
int stmn[1000005][21];
int cmax(int x,int y){
	if(p[x]>p[y]) return x;
	return y;
}
int cmin(int x,int y){
	if(p[x]<p[y]) return x;
	return y;
}
int qmx(int l,int r){
	if(l>r||l==0||r==0) return 0; 
	int k=__lg(r-l+1);
	return cmax(stmx[l][k],stmx[r-(1<<k)+1][k]);
}
int qmn(int l,int r){
	if(l>r||l==0||r==0) return 0;
	int k=__lg(r-l+1);
	return cmin(stmn[l][k],stmn[r-(1<<k)+1][k]);
}
int L[1000005],R[1000005];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0); 
	cin>>n>>m>>seed>>A>>B>>C;
	for(int i=1;i<=n;i++){
		cin>>p[i];
		stmx[i][0]=stmn[i][0]=i;
	}
	for(int j=1;j<=20;j++){
		for(int i=1;i<=n;i++){
			int k=i+(1<<(j-1));
			if(k>n) break;
			stmx[i][j]=cmax(stmx[i][j-1],stmx[k][j-1]);
			stmn[i][j]=cmin(stmn[i][j-1],stmn[k][j-1]);
		}
	}
	stack<int> S;
	for(int i=1;i<=n;i++){
		while(!S.empty()&&p[S.top()]>p[i]){
			R[S.top()]=i;
			S.pop(); 
		}
		S.push(i);
	}
	while(!S.empty()){
		R[S.top()]=0;
		S.pop();
	}
	for(int i=n;i>=1;i--){
		while(!S.empty()&&p[S.top()]>p[i]){
			L[S.top()]=i;
			S.pop(); 
		}
		S.push(i);
	}
	while(!S.empty()){
		L[S.top()]=0;
		S.pop();
	}
	long long fans=0;
	for(int i=1;i<=m;i++){
		pair<int,int> qry=gen();
		int l=qry.first,r=qry.second;
		int x=qmx(l,r);
		int y=qmn(l,x-1),z=qmn(x+1,r);
		int ans=0;
		if(l!=x) ans=max(ans,p[qmx(l,y)]);
		if(x!=r) ans=max(ans,p[qmx(z,r)]);
		if(x==r) ans=max(ans,p[qmx(y,x-1)]);
		else{
			int lpos=L[z];
			ans=max(ans,p[qmx(y,lpos)]);
		}
		if(l==x) ans=max(ans,p[qmx(x+1,z)]);
		else{
			int rpos=R[y];
			ans=max(ans,p[qmx(rpos,z)]);
		}
		if(y&&z) ans=max(ans,max(p[y],p[z])); 
//		cout<<ans<<"\n";
		fans=fans^(1ll*i*ans); 
	}
	cout<<fans<<"\n";
	return 0;
}
```
