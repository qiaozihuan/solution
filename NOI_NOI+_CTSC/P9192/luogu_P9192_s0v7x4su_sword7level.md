### 题意：
有一个字符串 $s$，令 $B(s)$ 表示通过删除 $s$ 中的零个或多个字符后，能够形成的 `bessie` 的最大重复次数。定义一个字符串的权值 $A(s)$ 表示字符串 $s$ 的所有子串的 $B(s)$ 之和。给定字符串 $t$，有 $u$ 次修改，每次修改原字符串 $t$ 的一个字符，你需要对于每个修改求出修改后字符串的权值。
### 题目分析：
我们先考虑有一个字符串 $s$，$B(s)$ 如何求？很显然删除任意字符即为选择一个子序列中含有 `bessie` 的最大次数。我们贪心考虑，从前往后遍历，定义一个匹配指针指向当前需要 `bessie` 中的那个字符，当前字符能匹配上当前需要字符，则匹配指针后移，若当前指针已指向最后，则加一个匹配成功的贡献，需要的从新变为第一个字符。这样求 $A(s)$ 显然时间复杂度是 $O(n^3)$ 的，无法完成。

我们在考虑如何快速求出 $A(s)$？我们根据前面求 $B(s)$ 的过程不难想到，动态规划用 $dp_i$ 表示以 $i$ 为右端点的所有答案之和。记录所有左端点当前需要的字符位置，只需记左端点需要每个位置分别的个数，用 $f_{i,j}$ 表示以右端点为 $i$ 左端点当前需要 `bessie` 中第 $j$ 个字符的个数。每往后走一个，就让需要第一个位置的左端点个数 $f_{i,0}$ 加一。若遇到某个字符就更新答案和需要数组。比如，遇到 `e`，则原来需要 `e` 的左端点变为需要下一个字符，即第一个 `e` 变为需要第一个 `s`，由于 `e` 也是最后一个字符，那么直接更新答案，让 $dp_i\leftarrow f_{i-1,5}$，然后更新需要字符数组 $f_{i,2}\leftarrow f_{i-1,1}$ 且 $f_{i,0}\leftarrow f_{i-1,5}$，然后让 $f_{i,1}=0$ 且 $f_{i,5}=0$，其他位置都由上一个位置传过来。最后答案即为 $\sum^{i\leq n}_{i=1}{dp_i}$。

我们发现他们都是线性变化的，线性变化就可以使用矩阵乘法。对于确定的字符串，每个位置都有确定的转移方法，且都有确定的转移矩阵。那么修改就可以构建矩阵，每次修改修改单点矩阵即可。用线段树维护整体矩阵乘法，求得答案。
### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define lc p<<1
#define rc p<<1|1
const int N=2e5+10;
string t;
int u,pos;
char c;
struct node{
	ll a[9][9];
}ans;
inline node mul(node a,node b){
	node res;
	memset(res.a,0,sizeof res.a);
	for(int i=0;i<9;i++){
		for(int j=0;j<9;j++){
			for(int k=0;k<9;k++) res.a[i][j]+=(a.a[i][k]*b.a[k][j]);
		}
	}
	return res;
}
inline node init(char c){
	node res;
	memset(res.a,0,sizeof res.a);
	for(int i=0;i<9;i++) res.a[i][i]=1;
	res.a[1][0]=1;res.a[2][3]=1;
	if(c=='b'){
		res.a[3][3]=0;res.a[2][3]=0;
		res.a[2][4]=1,res.a[3][4]=1;
	}else if(c=='e'){
		res.a[4][4]=0,res.a[4][5]=1;res.a[8][3]=1;
		res.a[8][8]=0,res.a[8][0]=1,res.a[8][1]=1;
	}else if(c=='s'){
		res.a[5][5]=0,res.a[5][6]=1;
		res.a[6][6]=0,res.a[6][7]=1;
	}else if(c=='i'){
		res.a[7][7]=0,res.a[7][8]=1;
	}
	return res;
}
struct Tree{
	node v;
	int l,r;
}tree[N*4];
inline void push_up(int p){
	tree[p].v=mul(tree[lc].v,tree[rc].v);
}
inline void build(int p,int l,int r){
	tree[p].l=l,tree[p].r=r;
	if(l==r){
		tree[p].v=init(t[l]);
		return;
	}
	int mid=(l+r)>>1;
	build(lc,l,mid);
	build(rc,mid+1,r);
	push_up(p);
}
inline void update(int p,int pos,char c){
	if(tree[p].l==tree[p].r){
		tree[p].v=init(c);
		return;
	}
	if(pos<=tree[lc].r) update(lc,pos,c);
	else update(rc,pos,c);
	push_up(p);
}
signed main(){
	cin.tie(0);cout.tie(0);
	ios::sync_with_stdio(false);
	cin>>t>>u;
	ans.a[0][2]=1;
	int n=t.size();
	t=" "+t;
	build(1,1,n);
	node res=mul(ans,tree[1].v);
	cout<<res.a[0][0]<<'\n';
	while(u--){
		cin>>pos>>c;
		update(1,pos,c);
		res=mul(ans,tree[1].v);
		cout<<res.a[0][0]<<'\n';
	}
	return 0;
} 
```
