## 本题思路：
这道题我们可以用平衡树加线段树的方式去做。

首先我们如果知道一个比他小的第一个出现且最大公因数不为一的位置，那么我们就很容易就可以用权值线段树去判断一个区间里是否有最大公因数不为一的两个数（每个位置记录前面第一个合法的，直接扫区间最大值看是否比左端点大就可以了）。

然后考虑怎么去找他前面第一个出现的与他最大公因数不为一的数。那么显然和每个数的质因数有关，那么一看数据范围，值域很小，最多只有九个不同的质数相乘，那么我们就可以对每一个质数开一棵平衡树，每次加入就扫一遍能整除他的质数，更改自己的值与他后继的值。删除就更新后继即可。
## 小贴士：
需要预处理每个数的质因数是多少，不然就像我一样时间复杂度直接起飞。
## 本题代码：
```cpp
#include<bits/stdc++.h>
#define int long long 
#define mid (tr[p].l+tr[p].r)/2
using namespace std;
int vis[1000006],jl[1000006];
int zs[500005],cnt;
void zss(int n){vis[1]=-1;
	for(int i=2;i<=n;i++){
		if(vis[i]==0){zs[++cnt]=i;vis[i]=cnt;}
		for(int j=1;j<=cnt&&zs[j]*i<=n;j++){
			vis[zs[j]*i]=-1;
			if(i%zs[j]==0) break;
		}
	}
}
struct f{int l,r,sum;}tr[300005*4];
void jianshu(int p,int l,int r){
	tr[p].l=l,tr[p].r=r;
	if(l==r){tr[p].sum=0;return;}
	jianshu(p*2,l,mid),jianshu(p*2+1,mid+1,r);
}
void xiugai(int p,int l,int k){
//	cout<<1;
	if(tr[p].l==tr[p].r){tr[p].sum=max(tr[p].sum,k);return;}
	if(l<=mid) xiugai(p*2,l,k);
	else xiugai(p*2+1,l,k);
	tr[p].sum=max(tr[p*2].sum,tr[p*2+1].sum);
}
void xiugai1(int p,int l,int k){
	if(tr[p].l==tr[p].r){tr[p].sum=k;return;}
	if(l<=mid) xiugai1(p*2,l,k);
	else xiugai1(p*2+1,l,k);
	tr[p].sum=max(tr[p*2].sum,tr[p*2+1].sum);
}
int cha(int p,int l,int r){
	if(tr[p].l>=l && tr[p].r<=r) return tr[p].sum;int ans=0;
	if(l<=mid) ans=cha(p*2,l,r);
	if(r>mid) ans=max(ans,cha(p*2+1,l,r));
	return ans;
}
struct ff{
	char op;int x,y;
}b[1000006];
int c[1000006],cnt2;
//平衡树 
#define ls t[p].ch[0]
#define rs t[p].ch[1]
struct fff{int ch[2],sum,rnd;}t[300000*9];
void split(int p,int &x,int &y,int k){
	if(!p){x=0;y=0;return;}
	if(t[p].sum<=k){x=p;split(rs,rs,y,k);}
	else{y=p;split(ls,x,ls,k);}
}
void merge(int &p,int x,int y){
	if(!x||!y){p=x+y;return;}
	if(t[x].rnd>=t[y].rnd){p=x;merge(rs,rs,y);}
	else{p=y;merge(ls,x,ls);}
}
int root[500005],cnt1;
int cha1(int k){int p=k;while(p){if(!rs)return t[p].sum;p=rs;}return 0;}
int cha2(int k){int p=k;while(p){if(!ls) return t[p].sum;p=ls;}return 0;}
int add(int k){
	cnt1++;
	t[cnt1].sum=k;
	t[cnt1].rnd=rand();
	t[cnt1].ch[0]=t[cnt1].ch[1]=0;
	return cnt1;
}
void jia(int p,int k){
	int x,y;
	split(root[p],x,y,k);
	int u=cha1(x),v=cha2(y);
	u=jl[u];v=jl[v];
	k=jl[k];if(u!=0)xiugai(1,k,u);if(v!=0)xiugai(1,v,k);
	merge(x,x,add(c[k]));merge(root[p],x,y);
}
int cha3(int p,int k){
	int ans=0;
	while(p){if(t[p].sum<=k)ans=max(ans,t[p].sum),p=rs;else p=ls;}
	return ans;
}
vector<int>s[1000005];
void gai(int u){
	int sum=0;
	for(int i=0;i<s[u].size();i++){
		int uu=s[u][i];
		int x,y;int v=cha3(root[vis[uu]],u-1);sum=max(sum,v);
	}
	if(sum!=0)sum=jl[sum];
	u=jl[u];
	xiugai1(1,u,sum);
}
void shan(int p,int k){
	int z,x,y;split(root[p],x,y,k);
	split(x,x,z,k-1);
	int u=cha2(y);merge(root[p],x,y);
	if(u)gai(u);
}
//
int vis1[300005];
bool viss[1000005];
signed main(){
//	freopen("hack.in","r",stdin);
//	freopen("whxx","w",stdout);
	srand(time(0));
	zss(1000000);
	int n,q,pdd=0;cin>>n>>q;
	for(int i=1;i<=q;i++){
		cin>>b[i].op;
		if(b[i].op=='S') cin>>b[i].x,c[++cnt2]=b[i].x,viss[b[i].x]=1;
		else cin>>b[i].x>>b[i].y;
		if(b[i].op!='S'){if(b[i].x!=1||b[i].y!=n) pdd=1;}
	}
	for(int i=1;i<=n;i++){
		int sum=i;if(viss[i]==0) continue;
		for(int j=1;j<=cnt;j++){
			if(zs[j]*zs[j]>sum) break;
			if(i%zs[j]==0) s[i].push_back(zs[j]);
			while(sum%zs[j]==0) sum/=zs[j];
		}
		if(sum>1) s[i].push_back(sum);
	}
	c[++cnt2]=1e18;
	sort(c+1,c+1+cnt2);jianshu(1,1,cnt2);
	for(int i=1;i<cnt2;i++){if(jl[c[i]]==0)jl[c[i]]=i;}
	for(int i=1;i<=q;i++){
		int x;
		if(b[i].op=='S'){
			x=jl[b[i].x];
			if(vis1[x]==0){
				vis1[x]=1;int xx=b[i].x;
				for(int j=0;j<s[xx].size();j++){
					jia(vis[s[xx][j]],b[i].x);
				}
			}
			else{
				x=jl[b[i].x];
				vis1[x]=0;int xx=b[i].x;
				for(int j=0;j<s[xx].size();j++){shan(vis[s[xx][j]],b[i].x);}
				xiugai1(1,x,0);
			}
		}
		else{
			x=lower_bound(c+1,c+1+cnt2,b[i].x)-c;
			int y=lower_bound(c+1,c+1+cnt2,b[i].y)-c;
			if(c[y]>b[i].y) y--;
			if(x>y) cout<<"NE"<<'\n';
			else{
				int op=cha(1,x,y);
				if(op>=x) cout<<"DA"<<'\n';
				else cout<<"NE"<<'\n';
			}
		}
	}
	return 0;
}
```
