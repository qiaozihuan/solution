#### [2022 ICPC Jakarta Regional] E. Substring Sort

给出三个长度均为 $n$ 的字符串 $A,B,C$，字符集为所有小写英文字母。

接下来给出 $q$ 次操作 $[l,r]$，表示将 $A[l,r],B[l,r],C[l,r]$ 按字典序从小到大排序，并按顺序重新填入 $A[l,r],B[l,r],C[l,r]$ 中。

输出所有操作执行完毕之后的三个字符串。

$1\le n,q\le 10^5$，$\texttt{3s,2G}$。

---

字典序的比较在这种动态修改的问题上非常难以维护，因此只能使用最朴素的哈希方法。

使用数据结构维护字符串哈希值，在比较两个串的字典序时二分位置并检查哈希值是否相同，即可得到第一个不同的位置并比出大小了。使用支持区间移动的数据结构，如 Splay 或 FHQ Treap 可以做到 $O(q\log^2n)$ 的时间复杂度。

然后恭喜你被卡常了，因为需要维护三个串的哈希值，并且在三个串上执行平衡树操作。

仔细思考之后发现首先平衡树是不需要的，因为三个字符串长度都相同，建出的线段树结构也是相同的，那么对于交换一段字符串，可以直接对位交换子树（用动态开点的方法去写），这样就省去了平衡树。

然后二分答案也是不需要的，线段树的结构自然支持线段树上二分，如果当前区间哈希值不同则检查左子树，如果左子树不同则递归左侧，否则递归右侧，这样还能节省一个 $\log$。

最后使用线段树上二分可以做到 $O(q\log n)$ 的复杂度，足以通过。

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=6e5+5;
const int mod1=991145149;
const int mod2=919191919;
int B1[N],B2[N],siz[N],ls[N<<2],rs[N<<2],rt[5],id[5];
char a[N],b[N],c[N];
int n,q,tsiz,l,r;
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
struct dat{ int len,H1,H2; } tr[N<<2];
dat operator + (const dat& a, const dat& b){ return {a.len+b.len,(a.H1+1ll*B1[a.len]*b.H1)%mod1,(a.H2+1ll*B2[a.len]*b.H2)%mod2}; }
void build(int& now, int l, int r, char* s){
	now=++tsiz;
	if (l==r) return tr[now]={1,s[l]-'a',s[l]-'a'},void();
	int mid=(l+r)>>1;
	build(ls[now],l,mid,s); build(rs[now],mid+1,r,s);
	tr[now]=tr[ls[now]]+tr[rs[now]];
}
dat query(int now, int l, int r, int x, int y){
	if (l==x && r==y) return tr[now];
	int mid=(l+r)>>1;
	if (mid>=y) return query(ls[now],l,mid,x,y);
	else if (mid<x) return query(rs[now],mid+1,r,x,y);
	else return query(ls[now],l,mid,x,mid)+query(rs[now],mid+1,r,mid+1,y);
}
void update(int& now1, int& now2, int& now3, int l, int r, int x, int y){
	if (l==x && r==y){
		int v1=now1,v2=now2,v3=now3;
		now1=id[1]==1?v1:(id[1]==2?v2:v3);
		now2=id[2]==1?v1:(id[2]==2?v2:v3);
		now3=id[3]==1?v1:(id[3]==2?v2:v3);
		return;
	}
	int mid=(l+r)>>1;
	if (mid>=y) update(ls[now1],ls[now2],ls[now3],l,mid,x,y);
	else if (mid<x) update(rs[now1],rs[now2],rs[now3],mid+1,r,x,y);
	else update(ls[now1],ls[now2],ls[now3],l,mid,x,mid),update(rs[now1],rs[now2],rs[now3],mid+1,r,mid+1,y);
	tr[now1]=tr[ls[now1]]+tr[rs[now1]];
	tr[now2]=tr[ls[now2]]+tr[rs[now2]];
	tr[now3]=tr[ls[now3]]+tr[rs[now3]];
}
void dfs(int now, int l, int r){
	if (l==r) return putchar(tr[now].H1+'a'),void();
	int mid=(l+r)>>1;
	dfs(ls[now],l,mid),dfs(rs[now],mid+1,r);
}
inline int check(int i, int j, int L, int s){
	int l=1,r=s,p=-1;
	while (l<=r){
		int mid=(l+r)>>1;
		dat val1=query(rt[i],1,n,L,L+mid-1);
		dat val2=query(rt[j],1,n,L,L+mid-1);
		if (val1.H1!=val2.H1 || val1.H2!=val2.H2) p=mid,r=mid-1;
		else l=mid+1;
	}
	if (p==-1) return 0;
	return query(rt[i],1,n,L+p-1,L+p-1).H1>query(rt[j],1,n,L+p-1,L+p-1).H1;
}
int main(){
	scanf("%d%d",&n,&q); B1[0]=B2[0]=1;
	for (int i=1; i<=n; i++){
		B1[i]=1ll*B1[i-1]*37%mod1;
		B2[i]=1ll*B2[i-1]*43%mod2;
	}
	scanf("%s%s%s",a+1,b+1,c+1);
	build(rt[1],1,n,a);
	build(rt[2],1,n,b);
	build(rt[3],1,n,c);
	for (; q; q--){
		scanf("%d%d",&l,&r);
		id[1]=1,id[2]=2,id[3]=3;
		for (int i=1; i<=3; i++)
			for (int j=i+1; j<=3; j++)
				if (check(id[i],id[j],l,r-l+1)) swap(id[i],id[j]);
		update(rt[1],rt[2],rt[3],1,n,l,r);
	}
	dfs(rt[1],1,n); puts("");
	dfs(rt[2],1,n); puts("");
	dfs(rt[3],1,n); puts("");
}
```
