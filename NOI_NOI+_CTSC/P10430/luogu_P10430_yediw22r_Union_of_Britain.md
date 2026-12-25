首先注意到问题等价于在 $\lang\{c_i-kD\}\rang$ 中选择和最大的递增子序列。显然，我干的事情就是每次选右边最大能选的。

然后画一个图：

![](https://cdn.luogu.com.cn/upload/image_hosting/w622bo8h.png?x-oss-process=image/resize,m_lfit,h_1700,w_2025)

注意到几个性质：

1.若做扫描线，只需维护最上面的线。

2.有相当多中间的线是“相似”的。

进一步：最上面一根线的相似关系改变（不再与下面相似）当 $c_i\ge c_{i-1}+D$。

当然重点是处理下降。下降时，前面的一根柱子需要不断转移到下面一根线。由于我们已经得知了和下面一根线的相似关系，我们可以维护若干（和下面一根线）相似的连续段，每次将连续段平移至需要的位置。之后。我们可能需要合并相似连续段。

还有一个小问题：搁浅了，没有下一根线怎么办（自然不存在相似）？这样的情况是不需要考虑的，因为这就是无解情况。

时间复杂度经过均摊是 $O(n\log n)$，由于需要对原序列区间减，查询和以及最小值。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=3e5+5,INF=1e9;
int n,D,q,c[maxn],L[maxn],ans[maxn],s[maxn];
int xds[maxn<<2],add[maxn<<2],mn[maxn<<2];
vector<int> e[maxn];
#define ls (k<<1)
#define rs (k<<1|1)
#define mid ((l+r)>>1)
void pushup(int k){xds[k]=xds[ls]+xds[rs],mn[k]=min(mn[ls],mn[rs]);}
void ADD(int k,int l,int r,int v){mn[k]+=v,xds[k]+=v*(r-l+1);add[k]+=v;}
void pushdown(int k,int l,int r){ADD(ls,l,mid,add[k]),ADD(rs,mid+1,r,add[k]);add[k]=0;}
void build(int k,int l,int r){
	if(l==r)return xds[k]=c[l],mn[k]=c[l],void();
	build(ls,l,mid),build(rs,mid+1,r);
	pushup(k);
}
void modify(int k,int l,int r,int x,int y,int v){
	if(x<=l&&r<=y)return ADD(k,l,r,v);
	pushdown(k,l,r);
	if(x<=mid)modify(ls,l,mid,x,y,v);
	if(mid<y)modify(rs,mid+1,r,x,y,v);
	pushup(k);
}
int query(int k,int l,int r,int x,int y){
	if(x<=l&&r<=y)return mn[k];
	pushdown(k,l,r);
	int res=INF;
	if(x<=mid)res=min(res,query(ls,l,mid,x,y));
	if(y>mid)res=min(res,query(rs,mid+1,r,x,y));
	return res;
}
int query2(int k,int l,int r,int x,int y){
	if(x<=l&&r<=y)return xds[k];
	pushdown(k,l,r);
	int res=0;
	if(x<=mid)res+=query2(ls,l,mid,x,y);
	if(y>mid)res+=query2(rs,mid+1,r,x,y);
	return res;
}
struct node{int l,r,vl,vr;};
bool cm(node a,node b){return a.vr+D>b.vl;}
node merge(node a,node b){return {a.l,b.r,a.vl,b.vr};}
bool cr(node a,node b){return a.vr>b.vl;}
node reduce(node a,node b){
	int d=(a.vr-b.vl+D-1)/D;
	a.vl-=d*D,a.vr-=d*D;
	modify(1,1,n,a.l,a.r,-d*D);
	return a;
}
node stk[maxn];int tp=0;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>D;
	for(int i=1;i<=n;i++)cin>>c[i],s[i]=s[i-1]+c[i];
	cin>>q;
	for(int i=1,R;i<=q;i++)cin>>L[i]>>R,e[R].push_back(i);
	build(1,1,n);
	for(int i=1;i<=n;i++){
		stk[++tp]={i,i,c[i],c[i]};
		while(tp>1&&(cm(stk[tp-1],stk[tp])||cr(stk[tp-1],stk[tp]))){
			if(cr(stk[tp-1],stk[tp]))stk[tp-1]=reduce(stk[tp-1],stk[tp]);
			else if(cm(stk[tp-1],stk[tp]))stk[tp-1]=merge(stk[tp-1],stk[tp]),tp--;
		}
		for(auto p:e[i]){
			int Mn=query(1,1,n,L[p],i),sum=query2(1,1,n,L[p],i);
			if(Mn<0)ans[p]=-1;
			else ans[p]=(s[i]-s[L[p]-1]-sum)/D;
		}
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<endl;
	return 0;
}
```
