# Solution

你说得对，但是我不会 CDQ 分治。

看到这道题第一眼是 CDQ + 前后缀优化建图之后再 DAG 上动态规划。~~可惜的是这样空间也变成了 $O(n \log^3 n)$ 的了。~~

所以我们为什么一定要把“建图”这件事搞出来？容易发现如果把 CDQ 分治当做一棵树形结构，那么我们进行 CDQ 分治实际上相当于后序遍历。而由于状态转移特有的性质，我们应当使用中序遍历：先计算 $[l,mid+1)$ 的答案，然后贡献到 $[mid+1,r+1)$ 中，最后计算 $[mid+1,r+1)$ 的答案。

其实这是简单的，我们先预处理每次进行 CDQ 套 CDQ 的过程中，两边按照前第二维排序后的结果（注意只需要记录外层 CDQ）。然后再进行一次 CDQ 套 CDQ（不过并不需要真正的排序了），每次按照预处理的结果进行里层 CDQ 转移即可。

注意在排序的时候，尽可能选择多关键字排序，这样保证贡献能被加上去。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=80000+10,MOD=998244353;
int n,m;
struct Node {int a,b,c,d,v,id,op;}t[MAXN];
vector<Node> st[MAXN<<2];
int comp(Node A,Node B) {
	if(A.b!=B.b) return A.b<B.b;
	if(A.c!=B.c) return A.c<B.c;
	if(A.d!=B.d) return A.d<B.d;
	return 1;
}
void cdq_init(int k,int l,int r) {
	if(l==r) return st[k].push_back(t[l]),void();
	int mid=l+r>>1,lson=k<<1,rson=k<<1|1;
	cdq_init(k<<1,l,mid),cdq_init(k<<1|1,mid+1,r);
	int pos1=0,pos2=0;
	while(pos1<st[lson].size()&&pos2<st[rson].size()) {
		if(comp(st[lson][pos1],st[rson][pos2])) st[k].push_back(st[lson][pos1++]),st[k][st[k].size()-1].op=1;
		else st[k].push_back(st[rson][pos2++]),st[k][st[k].size()-1].op=0;
	}
	while(pos1<st[lson].size()) st[k].push_back(st[lson][pos1++]),st[k][st[k].size()-1].op=1;
	while(pos2<st[rson].size()) st[k].push_back(st[rson][pos2++]),st[k][st[k].size()-1].op=0;
	return ;
}
int lsh[MAXN],tot; Node tt[MAXN],tmp[MAXN];
struct INFO {ll mx,cnt;}bt[MAXN],ans[MAXN];
INFO operator +(INFO A,int B) {return {A.mx+B,A.cnt};}
INFO operator +(INFO A,INFO B) {return {max(A.mx,B.mx),((A.mx>=B.mx)*A.cnt+(A.mx<=B.mx)*B.cnt)%MOD};}
void update(int pos,INFO ix) {while(pos<=m) bt[pos]=bt[pos]+ix,pos=pos+(pos&-pos);return ;}
INFO query(int pos) {INFO ans={0,0}; while(pos) ans=ans+bt[pos],pos=pos-(pos&-pos);return ans;}
void clr(int pos) {while(pos<=m) bt[pos]={0,0},pos=pos+(pos&-pos);return ;}
void cdq(int l,int r) {
	if(l==r) return ;
	int mid=l+r>>1;
	cdq(l,mid),cdq(mid+1,r);
	int pos1=l,pos2=mid+1,tpos=l-1;
	while(pos1<=mid&&pos2<=r) {
		if(tt[pos1].c<=tt[pos2].c) {
			if(tt[pos1].op) update(tt[pos1].d,ans[tt[pos1].id]);
			tmp[++tpos]=tt[pos1],pos1++;
		}
		else {
			if(!tt[pos2].op) ans[tt[pos2].id]=ans[tt[pos2].id]+(query(tt[pos2].d)+tt[pos2].v);
			tmp[++tpos]=tt[pos2],pos2++;
		}
	}
	while(pos1<=mid) {
		if(tt[pos1].op) update(tt[pos1].d,ans[tt[pos1].id]);
		tmp[++tpos]=tt[pos1],pos1++;
	}
	while(pos2<=r) {
		if(!tt[pos2].op) ans[tt[pos2].id]=ans[tt[pos2].id]+(query(tt[pos2].d)+tt[pos2].v);
		tmp[++tpos]=tt[pos2],pos2++;
	}
	ffor(i,l,r) clr(tt[i].d);
	ffor(i,l,r) tt[i]=tmp[i];
	return ;
}
void solve(vector<Node> vc) {
	tot=0; for(auto id:vc) tt[++tot]=id;
	cdq(1,tot);
	return ;
}
void dfs(int k,int l,int r) {
	if(l==r) return ;
	int mid=l+r>>1;
	dfs(k<<1,l,mid),solve(st[k]),dfs(k<<1|1,mid+1,r);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) cin>>t[i].a>>t[i].b>>t[i].c>>t[i].d>>t[i].v,t[i].id=i,ans[i]={t[i].v,1},lsh[++tot]=t[i].d;
	sort(lsh+1,lsh+tot+1),tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	ffor(i,1,n) t[i].d=lower_bound(lsh+1,lsh+tot+1,t[i].d)-lsh;
	m=tot;
	sort(t+1,t+n+1,[](Node A,Node B) {
		if(A.a!=B.a) return A.a<B.a;
		if(A.b!=B.b) return A.b<B.b;
		if(A.c!=B.c) return A.c<B.c;
		if(A.d!=B.d) return A.d<B.d;	
		return false;
	});
	cdq_init(1,1,n),dfs(1,1,n);
	INFO res={0,0};
	ffor(i,1,n) res=res+ans[i];
	cout<<res.mx;
	return 0;
}
//菊花殘 滿地傷 你的笑容剪不斷 徒留我孤單在湖面成雙 
```
