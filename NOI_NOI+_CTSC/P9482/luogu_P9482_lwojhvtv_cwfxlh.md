# [P9482](https://www.luogu.com.cn/problem/P9482)    

题面中的比较操作有一个 reverse，于是考虑在串 $s$ 后面接上一个 $R(s)$，变成 $t=s[1]s[2]s[3]\dots s[n]\inf s[n]s[n-1]\dots s[2]s[1](-\inf)$，插入了两个 $\inf$ 的目的是为了方便计算，避免其他分讨。       

令 $m=2\times n+2$，对于一组 $(i,k)$，其合法的必要条件是 $t[i,m]<t[m-i+1-2\times k,m]$，必要性是显然的。考虑什么时候这个条件不充分，有可能的是 $[i,i+2\times k-1]$ 是一个回文串，同时这个回文串扩展后的两端 $[l,r]$ 满足 $s[l-1]>s[r+1]$，这样就导致上面那一个条件成立，但是 $s[i,i+k-1]=R(s[i+k,i+2\times k-1])$。我们找到所有这样的极长回文串（上面插入的两个 $\inf$ 可以避免在边界处分讨），从答案中减去这些串的贡献即可。第一部分的贡献可以对 $t$ 建出后缀数组然后扫描线，第二部分求出回文半径后扫描线即可，复杂度 $O((n+q)\log n)$。    

代码：   

```cpp
#include<bits/stdc++.h>
#define MOD 998244353
#define P 13331
using namespace std;
int tppp,t,n,m,q,a[500003],b[500003],qq[500003][2],ans[500003],c[500003],x[500003],y[500003],sa[500003],tot,sgm,lft,rgt,mid;
int hsv[500003],nhsv[500003],fsp[500003];
vector<int>qlst[500003];
vector<int>q2lst[500003];
string s;
int gethsv(int l,int r){return (((hsv[r]-1ll*hsv[l-1]*fsp[r-l+1])%MOD)+MOD)%MOD;}
int ngethsv(int l,int r){return (((nhsv[l]-1ll*nhsv[r+1]*fsp[r-l+1])%MOD)+MOD)%MOD;}
int lowbit(int X){return (X&(-X));}
class BIT{
	public:
		int TreeAr[500003];
		void init(){
			for(int i=0;i<=2*n+4;i++)TreeAr[i]=0;
			return;
		}
		void modify(int wz,int val){
			for(int i=wz;i<=2*n+4;i+=lowbit(i))TreeAr[i]+=val;
			return;
		}
		int Query(int l,int r){
			if(l>r)return 0;
			if(r<0||l>2*n+4)return 0;
			r=min(r,2*n+4);
			l=max(l,0);
			int ret=0;
			for(int i=r;i;i-=lowbit(i))ret+=TreeAr[i];
			for(int i=l-1;i;i-=lowbit(i))ret-=TreeAr[i];
			return ret;
		}
}T1,T2;
int main(){
	ios::sync_with_stdio(false);
	cin>>tppp>>t;
	fsp[0]=1;
	for(int i=1;i<=500000;i++)fsp[i]=1ll*fsp[i-1]*P%MOD;
	while(t--){
		cin>>n>>q>>s;
		m=n*2+2;
		for(int i=1;i<=n;i++)a[i]=b[i]=b[m-i]=s[i-1];
		b[n+1]=200;
		b[m]=1;
		sgm=max(m,200);
		for(int i=1;i<=sgm;i++)c[i]=0;
		for(int i=1;i<=m;i++)c[x[i]=b[i]]++;
		for(int i=1;i<=sgm;i++)c[i]+=c[i-1];
		for(int i=1;i<=m;i++)sa[c[x[i]]--]=i;
		for(int k=1;k<=m;k<<=1){
			tot=0;
			for(int i=m-k+1;i<=m;i++)y[++tot]=i;
			for(int i=1;i<=m;i++)if(sa[i]>k)y[++tot]=sa[i]-k;
			for(int i=1;i<=sgm;i++)c[i]=0;
			for(int i=1;i<=m;i++)c[x[i]]++;
			for(int i=1;i<=sgm;i++)c[i]+=c[i-1];
			for(int i=tot;i;i--)sa[c[x[y[i]]]--]=y[i],y[i]=0;
			tot=1;
			swap(x,y);
			x[sa[1]]=1;
			for(int i=2;i<=m;i++){
				if(y[sa[i]]==y[sa[i-1]]&&y[sa[i]+k]==y[sa[i-1]+k])x[sa[i]]=tot;
				else x[sa[i]]=++tot;
			}
		}
		for(int i=1;i<=n;i++)hsv[i]=(1ll*hsv[i-1]*P+a[i])%MOD;
		nhsv[n+1]=0;
		for(int i=n;i;i--)nhsv[i]=(1ll*nhsv[i+1]*P+a[i])%MOD;
		for(int i=1;i<=m;i++){
			qlst[i].clear();
			qlst[i].shrink_to_fit();
			q2lst[i].clear();
			q2lst[i].shrink_to_fit();
		}
		for(int i=1;i<=q;i++){
			cin>>qq[i][0]>>qq[i][1];
			qq[i][1]=min(qq[i][1],(n-qq[i][0]+1)/2);
		}
		for(int i=1;i<=q;i++)qlst[qq[i][0]].emplace_back(i);
		T1.init();
		T2.init();
		for(int i=m;i;i--){
			for(auto j:qlst[sa[i]]){
				if(sa[i]%2==0)ans[j]=T1.Query(2*n+3-sa[i]-2*qq[j][1],2*n+3-sa[i]-2);
				else ans[j]=T2.Query(2*n+3-sa[i]-2*qq[j][1],2*n+3-sa[i]-2);
			}
			if(sa[i]%2==1)T1.modify(sa[i],1);
			else T2.modify(sa[i],1);
		}
		for(int i=2;i<=n;i++){
			lft=0;
			rgt=min(i-1,n-i+1);
			while(lft<rgt){
				mid=((lft+rgt)>>1)+1;
				if(gethsv(i,i+mid-1)==ngethsv(i-mid,i-1))lft=mid;
				else rgt=mid-1;
			}
			if(lft==0)continue;
			if(i+lft-1==n||i-lft==1)continue;
			if(a[i+lft]>a[i-lft-1])continue;
			q2lst[i-lft].emplace_back(i-1);
		}
		T1.init();
		for(int i=1;i<=n;i++){
			for(auto j:q2lst[i])T1.modify(j,1);
			for(auto j:qlst[i])ans[j]-=T1.Query(qq[j][0],qq[j][0]+qq[j][1]-1);
		}
		for(int i=1;i<=q;i++)cout<<ans[i]<<endl;
	}
	return 0;
}
```
