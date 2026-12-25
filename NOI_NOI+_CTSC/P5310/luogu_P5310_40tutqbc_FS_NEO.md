这是只需哈希和 BIT 的做法。

我们要动态维护 A 字串排名数组的 hash 值，具体的，需维护 $\sum{tk_i \; P^{n-i}}$。窗口往右动一格，比要删去的左端点大的数 $rk$ 减一，比加入右端点数大的数 $rk$ 加一，然后整个 hash 值乘 $P$，最后加入新的右端点带来的贡献。于是以权值为索引建立树状数组，维护对应的 $P^{n-i} \times inv_{tag}$，整个 hash 值乘 $P$ 就打 $tag$，加入新的数要乘上 $tag$ 的逆元。

写完发现普通单 hash 过不掉，换个大模数可过。

```cpp
/*

		2026.2.2

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define int __int128
#define fi first
#define se second
#define pb push_back
#define RG register
using namespace std;
const int MAXN=1000005;
const int P=233,mod=1000000000000000003,IP=94420600858369099;
int n,m,k,fk,fk1[MAXN],fk2[MAXN],tar,p[MAXN],s,tag=1,itag=1;
int a[MAXN],aa[MAXN],b[MAXN];
map<int,long long>cnt;
int pw(int base,int t){
	int ans=1;
	while(t)ans=((t&1)?ans*base%mod:ans),base=base*base%mod,t>>=1;
	return ans;
}
struct node{
	int c[MAXN],s;
	void init(){memset(c,0,sizeof(c));}
	int ask(int x){int ans=0;for(;x;x-=(x&-x))ans=(ans+c[x])%mod;return ans;}
	void add(int x,int t){s=(s+t)%mod;for(;x<MAXN;x+=(x&-x))c[x]=(c[x]+t)%mod;}
}tr,trp;
inline int gt(int x){return (x%mod+mod)%mod;}
int fkgt(){long long t;cin>>t;return t;}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	p[0]=1;
	for(int i=1;i<MAXN;i++)p[i]=p[i-1]*P%mod;
	n=fkgt(),m=fkgt(),k=fkgt();
	for(int i=1;i<=n;i++)a[i]=fkgt(),aa[++fk]=a[i];
	for(int i=1;i<=m;i++)b[i]=fkgt(),aa[++fk]=b[i];
	for(int i=1;i<=k;i++)fk1[i]=fkgt(),fk2[i]=fkgt(),aa[++fk]=fk2[i];
	sort(aa+1,aa+1+fk);fk=unique(aa+1,aa+1+fk)-(aa+1);
	for(int i=1;i<=n;i++)a[i]=lower_bound(aa+1,aa+1+fk,a[i])-aa;
	for(int i=1;i<=m;i++)b[i]=lower_bound(aa+1,aa+1+fk,b[i])-aa;
	for(int i=1;i<=k;i++)fk2[i]=lower_bound(aa+1,aa+1+fk,fk2[i])-aa;
	for(int i=1;i<=m;i++)tr.add(a[i],1);
	for(int i=1;i<=m;i++){
		int t=tr.ask(a[i]);
		trp.add(a[i],p[m-i]);
		s=(s+p[m-i]*t%mod)%mod;
	}
	cnt[s]++;
	for(int i=1;i<=n-m;i++){
		int t=tr.ask(a[i]),tp=trp.ask(a[i])-trp.ask(a[i]-1);
		tr.add(a[i],-1);trp.add(a[i],-tp);
		s=gt(s-t*tp%mod*tag%mod);
		s=gt(s-(trp.s-trp.ask(a[i]))*tag%mod);
		tr.add(a[i+m],1);
		t=tr.ask(a[i+m]);
		s=gt(s+(trp.s-trp.ask(a[i+m]))*tag%mod);
		s=s*P%mod;tag=tag*P%mod,itag=itag*IP%mod;
		trp.add(a[i+m],itag);
		s=gt(s+t);cnt[s]++;
	}
	tr.init();trp.init();s=0;
	for(int i=1;i<=m;i++)tr.add(b[i],1);
	for(int i=1;i<=m;i++){
		int t=tr.ask(b[i]);
		trp.add(b[i],p[m-i]);
		s=(s+p[m-i]*t%mod)%mod;
	}
	for(int i=1;i<=k;i++){
		int t=tr.ask(b[fk1[i]]),ts=trp.ask(b[fk1[i]])-trp.ask(b[fk1[i]]-1);
		s=(s-t*ts%mod-(trp.s-trp.ask(b[fk1[i]])))%mod;
		tr.add(b[fk1[i]],-1);trp.add(b[fk1[i]],-ts);
		b[fk1[i]]=fk2[i];
		tr.add(fk2[i],1);
		t=tr.ask(fk2[i]);
		trp.add(fk2[i],ts);
		s=(s+t*ts%mod+trp.s-trp.ask(fk2[i]))%mod;s=gt(s);
		cout<<cnt[s]<<"\n";
	}
	return 0;
}
```
