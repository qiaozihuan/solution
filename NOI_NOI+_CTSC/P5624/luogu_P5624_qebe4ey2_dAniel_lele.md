考虑莫队。

不难发现 $\gcd(i,j)=\sum\limits_{k\mid i,k\mid j}\varphi(k)$。预处理出 $\varphi(k)$。

在莫队移动端点的时候，将 $k\mid a_i$ 全部加入或移除。对于某个数 $x$，如果目前出现次数为 $cnt_x$，则贡献为 $cnt_x^2\times\varphi(x)$。

由于数据随即生成，总复杂度 $O(n\sqrt q\ln n)$。（$\ln n$ 是因为调和级数）

```cpp
#include<bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
using namespace std;
int a[100005];
vector<int> vc[100005];
int isp[100005],phi[100005],prm[100005],tot,cnt[100005],l,r,ret[100005],ans;
struct qry{
	int l,r,pos;
}b[100005];
bool cmp(qry x,qry y){
	return (x.l/300==y.l/300)?x.r<y.r:x.l<y.l;
}
void modifypos(int v,int cg){
	ans-=phi[v]*cnt[v]*cnt[v];
	cnt[v]+=cg;
	ans+=phi[v]*cnt[v]*cnt[v];
}
void modify(int pos,int cg){
	for(auto v:vc[pos]) modifypos(v,cg);
}
void move(int tol,int tor){
	while(r<tor) modify(++r,1);
	while(l>tol) modify(--l,1);
	while(r>tor) modify(r--,-1);
	while(l<tol) modify(l++,-1);
}
signed main(){
	phi[1]=1;
	for(int i=2;i<=100000;i++) isp[i]=1;
	for(int i=2;i<=100000;i++){
		if(isp[i]) phi[i]=i-1,prm[++tot]=i;
		for(int j=1;j<=tot&&i*prm[j]<=100000;j++){
			isp[i*prm[j]]=0;
			if(i%prm[j]==0){
				phi[i*prm[j]]=phi[i]*prm[j];
				break;
			}
			phi[i*prm[j]]=phi[i]*phi[prm[j]];
		}
	}
	int n,q; cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		for(int j=1;j*j<=a[i];j++){
			if(a[i]%j==0){
				vc[i].push_back(j);
				if(j*j!=a[i]){
					vc[i].push_back(a[i]/j);
				}
			} 
		}
	}
	for(int i=1;i<=q;i++) cin>>b[i].l>>b[i].r,b[i].pos=i;
	sort(b+1,b+q+1,cmp);
	l=1,r=0;
	for(int i=1;i<=q;i++){
		move(b[i].l,b[i].r);
		ret[b[i].pos]=ans;
	}
	for(int i=1;i<=q;i++) cout<<ret[i]<<"\n";
	return 0;
}
```
