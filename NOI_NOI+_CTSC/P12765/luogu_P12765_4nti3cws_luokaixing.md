## P12765 [POI 2018 R3] 三座塔 2 Three towers 2 题解

### 前置约定

因为模拟赛用的是 $1,2,3$ 序列，而且字符串不好处理，所以下文使用 $1,2,3$ 序列。

### 分析

先讨论枚举 $l$，找到最大的 $r$ 的情况。这样当然是将 $r$ 从右往左缩最好了。

先预处理前缀和 $ s_{1/2/3},_i$，表示前 $i$ 个元素中 $1/2/3$ 的个数。

对于不合法的区间 $[l,r]$，有以下几种情况：

1. 有两种数出现次数相等，令他们为 $(x,y)$ ，出现次数为 $p$，剩下的数为 $z$，出现次数为 $t$。
   - $t>p$，此时若减少 $t$，对合法性无影响；若减少 $p$ 则直接变为合法。所以该情况下，可以直接跳过连续的 $z$，那么预处理数组 $lstL_x,_i$，表示 $i$ 之前最近的非 $x$ 的元素下标，跳到$lstL_z,_r$。但要注意，若 $t$ 减小到 $p$ （而且不能使 $t<p$），则进入另一情况讨论。
   - $t=p-1$，由于在 $t=p$ （该情况一定由 $t=p$ 转移得到）的时候已经跳过 $jumpL$ （见下文第2点）了，所以接下来的数要么是 $z$，此时跳过连续的片段，得到情况 $t\le p-2$；要么是 $x,y$ 之一，且至少有连续的 $2$ 个，此时直接减掉 $2$ 个就合法。所以这种情况只需要 $3$ 步就可以完成。
   - $t\le p-2$，此时若减少 $p$，则直接变为合法；若减少 $t$，则对合法性无影响。所以直接跳过连续的 $z$，跳到 $lstL_z,_i$。
2. 三种数出现次数相等。此时若每个数各减少一次，对合法性无影响，所以可以直接跳过形如 $[1,2,3]$ 的连续段，预处理数组 $jumpL_i$，表示从 $i$ 跳到最近的没有形如 $[1,2,3]$ 片段的位置，转移：

$$
jumpL_i=\begin{cases}i,&\text{$[a_{i-2},a_{i-1},a_i]$ 不是形如 $[1,2,3]$ 的形式}\\ jumpL_{i-3},&\text{否则}\end{cases}
$$

​		跳过之后，直接将 $a_i$ 减去，得到情况 $t=p-1$。

枚举 $r$ 的情况与之类似，不再赘述。

由于模拟赛中加强为 $q(q\le 2\times 10^5)$ 次询问，每次询问区间 $[l,r]$ 的答案，所以需要一个性质来优化。思考如果只有两种元素的情况，那么对于一个合法的区间，一定能够在拓展至多 $2$ 个元素的操作下获得一个更长的合法区间。那三种元素的情况或许也有类似的性质，经过猜测和打表验证，得出性质：对于一个合法的区间，一定能够在拓展至多 $6$ 个元素的操作下获得一个更长的合法区间。要验证这个只需要枚举 $7^2\times 3^6=35721$ 种情况（让 $3$ 种元素的出现次数都减去最小的出现次数，得到 $(0,cnt_1,cnt_2)$，若 $cnt_1\ge7$，则视作 $7$，$cnt_2$ 同理）。那么其实只需要考虑下列 $5$ 种情况，就可以算出最大值：$(l,r),(l+1,r),(l+2,r),(l,r+1),(l,r+2)$，因为如果 $[l,r]$ 中有合法区间，那么它一定可以拓展到这 $5$ 种情况之一。这将单次查询的时间复杂度降至 $O(1)$，无需 $O(n)$ 枚举端点。

### 具体的实现流程

1. 预处理 $jumpL_i,jumpR_i,lstL_x,_i,lstR_x,_i$。
2. 对区间 $[l,r]$，先判断区间长度是否足够，再判断是否合法，如果合法直接返回长度。
3. 如果不合法，先尝试回缩 $3$ 个元素（处理 $t=p-1$ 的情况），如果回缩过程中合法，则直接返回长度；若过程中出现了形如 $[1,2,3]$ 的形式，则直接跳 $jump_i$。
4. 在跳完 $jump_i$之后，应该得到只有两种元素出现次数相等的情况，此时跳 $lst_z,_i$，注意要避免直接从 $t>p\to t<p$ 的情况，这时候应该只跳到 $t=p$，并跳 $jump_i$。
5. 跳完之后重复上述 $2,3,4$ 操作，直到找到合法区间或无解。

### 代码

```cpp number-lines
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int n,q,l,r,C,s[4][N],ans,a[N],jR[N],jL[N];
int lstL[4][N],lstR[4][N];
string T;
bool same(int l,int r){
	int x=s[1][r]-s[1][l-1];
	int y=s[2][r]-s[2][l-1];
	int z=s[3][r]-s[3][l-1];
	return x==y&&y==z;
}
bool check(int l,int r){
	int x=s[1][r]-s[1][l-1];
	int y=s[2][r]-s[2][l-1];
	int z=s[3][r]-s[3][l-1];
	return x!=y&&y!=z&&x!=z;
}
int askL(int l,int r){
	if(l>=r)return 0;
	if(check(l,r))return r-l+1;
	for(int j=1;j<=3;j++){
		r--;
		if(l>=r)return 0;
		if(check(l,r))return r-l+1;
		if(same(l,r))break;
	}
	int x=s[1][r]-s[1][l-1];
	int y=s[2][r]-s[2][l-1];
	int z=s[3][r]-s[3][l-1];
	if(x==y&&y==z)return askL(l,jL[r]-1);
	int t=x^y^z,p=x+y+z-t>>1,c=(t==x?1:(t==y?2:3));
	int nxt=lstL[c][r]-1;
	if(t>p)nxt=max(nxt,r-(t-p));
	return askL(l,nxt);
}
int askR(int l,int r){
	if(l>=r)return 0;
	if(check(l,r))return r-l+1;
	for(int j=1;j<=3;j++){
		l++;
		if(l>=r)return 0;
		if(check(l,r))return r-l+1;
		if(same(l,r))break;
	}
	int x=s[1][r]-s[1][l-1];
	int y=s[2][r]-s[2][l-1];
	int z=s[3][r]-s[3][l-1];
	if(x==y&&y==z)return askR(jR[l]+1,r);
	int t=x^y^z,p=x+y+z-t>>1,c=(t==x?1:(t==y?2:3));
	int nxt=lstR[c][l]+1;
	if(t>p)nxt=min(nxt,l+t-p);
	return askR(nxt,r);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	cin>>T;
	T=' '+T;
	for(int i=1;i<=n;i++){
		if(T[i]=='B')a[i]=1;
		else if(T[i]=='S')a[i]=2;
		else a[i]=3;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=3;j++){
			s[j][i]+=s[j][i-1];
			if(a[i]==j)s[j][i]++;
			if(a[i]==j)lstL[j][i]=lstL[j][i-1];
			else lstL[j][i]=i;
		}
		if(i<3||same(i-2,i)==false)jL[i]=i;
		else jL[i]=jL[i-3];
	}
	jR[n+1]=n+1; 
	lstR[1][n+1]=lstR[2][n+1]=lstR[3][n+1]=n+1;
	for(int i=n;i>=1;i--){
		for(int j=1;j<=3;j++){
			if(a[i]==j)lstR[j][i]=lstR[j][i+1];
			else lstR[j][i]=i;
		}
		if(i>n-2||same(i,i+2)==false)jR[i]=i;
		else jR[i]=jR[i+3];
	}
	ans=0;
	l=1,r=n;
	for(int i=0;i<3;i++){
		ans=max(ans,askL(l+i,r));
		ans=max(ans,askR(l,r-i));
	}
	if(ans)cout<<ans;
	else cout<<"NIE";
	return 0;
}
```
