# Solution

显然要把贡献拆开计算。

也就是你需要对每种颜色求出，有多少种选取方案使得包含了至少一个这种颜色。显然正难则反，求出有多少种选取方案这种颜色一个都没有包含。

那你有一个很基础的思路：对于每种颜色维护 $cnt_i$ 表示有多少种方案使得 $i$ 不出现，维护 $cnt_i$ 的和。

发现你对 $cnt_i$ 的操作只有单点乘除，所以直接维护线性数组即可？

注意到会出现乘除 $0$ 的情况。不过不太重要，你维护 $zero_i$ 表示 $i$ 处乘了多少个 $0$，$rcnt_i$ 表示不考虑 $0$ 时 $i$ 的答案（即 $cnt_i = rcnt_i [zero_i = 0]$）。

复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,MOD=19260817;
int n,m,len[MAXN],tot,lsh[MAXN],px[MAXN],py[MAXN],pv[MAXN];
vector<int> ar[MAXN];
map<pair<int,int>,set<int>> st;
map<pair<int,int>,int> val;
int rcnt[MAXN],zero[MAXN];
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,n) cin>>len[i];
	ffor(i,1,n) {
		ar[i].resize(len[i]+1);
		ffor(j,1,len[i]) cin>>ar[i][j],lsh[++tot]=ar[i][j];	
	}
	ffor(i,1,m) cin>>px[i]>>py[i]>>pv[i],lsh[++tot]=pv[i];
	sort(lsh+1,lsh+tot+1),tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	ffor(i,1,n) ffor(j,1,len[i]) ar[i][j]=lower_bound(lsh+1,lsh+tot+1,ar[i][j])-lsh;
	ffor(i,1,m) pv[i]=lower_bound(lsh+1,lsh+tot+1,pv[i])-lsh;
	ffor(i,1,n) ffor(j,1,len[i]) st[{i,ar[i][j]}].insert(j);
	int mul=1;
	ffor(i,1,n) mul=len[i]*(len[i]+1)/2%MOD*mul%MOD;
	ffor(i,1,tot) rcnt[i]=mul,zero[i]=0;
	for(auto pr:st) {
		int h=pr.first.first,col=pr.first.second,c=0;
		auto stx=pr.second;
		int lst=0;
		stx.insert(len[h]+1);
		for(auto id:stx) c=(c+(id-lst)*(id-lst-1)/2)%MOD,lst=id;
		if(c) rcnt[col]=rcnt[col]*qpow(len[h]*(len[h]+1)/2%MOD,MOD-2)%MOD*c%MOD,val[pr.first]=c;
		else rcnt[col]=rcnt[col]*qpow(len[h]*(len[h]+1)/2%MOD,MOD-2)%MOD,zero[col]++,val[pr.first]=0;
	}
	int sum=0;
	ffor(i,1,tot) sum=(sum+(zero[i]==0)*rcnt[i])%MOD;
	cout<<((tot*mul-sum)%MOD+MOD)%MOD<<'\n';
	ffor(i,1,m) {
		int mzx=ar[px[i]][py[i]],v=val[{px[i],mzx}];
		if(mzx==pv[i]) {cout<<((tot*mul-sum)%MOD+MOD)%MOD<<'\n';continue ;}
		sum=(sum-(zero[mzx]==0)*rcnt[mzx]-(zero[pv[i]]==0)*rcnt[pv[i]])%MOD;
		if(v==0) zero[mzx]--;
		else rcnt[mzx]=rcnt[mzx]*qpow(v,MOD-2)%MOD;
		
		auto it=st[{px[i],mzx}].find(py[i]);
		int lst=-1,nxt=-1;
		if(it!=st[{px[i],mzx}].begin()) lst=*prev(it);
		else lst=0;
		if(it!=--st[{px[i],mzx}].end()) nxt=*next(it);
		else nxt=len[px[i]]+1;
		
		val[{px[i],mzx}]=(val[{px[i],mzx}]-(py[i]-lst)*(py[i]-lst+1)/2)%MOD;
		val[{px[i],mzx}]=(val[{px[i],mzx}]-(nxt-py[i])*(nxt-py[i]+1)/2)%MOD;
		val[{px[i],mzx}]=(val[{px[i],mzx}]+(nxt-lst)*(nxt-lst+1)/2)%MOD;
		
		v=val[{px[i],mzx}];
		if(v==0) zero[mzx]++;
		else rcnt[mzx]=rcnt[mzx]*v%MOD;
		
		if(val.count({px[i],pv[i]})==0) val[{px[i],pv[i]}]=len[px[i]]*(len[px[i]]+1)/2%MOD;
		v=val[{px[i],pv[i]}];
		if(v==0) zero[pv[i]]--;
		else rcnt[pv[i]]=rcnt[pv[i]]*qpow(v,MOD-2)%MOD;
		
		it=st[{px[i],pv[i]}].lower_bound(py[i]);
		lst=-1,nxt=-1;
		if(it!=st[{px[i],pv[i]}].begin()) lst=*prev(it);
		else lst=0;
		if(it!=st[{px[i],pv[i]}].end()) nxt=*it;
		else nxt=len[px[i]]+1;
		
		val[{px[i],pv[i]}]=(val[{px[i],pv[i]}]+(py[i]-lst)*(py[i]-lst+1)/2)%MOD;
		val[{px[i],pv[i]}]=(val[{px[i],pv[i]}]+(nxt-py[i])*(nxt-py[i]+1)/2)%MOD;
		val[{px[i],pv[i]}]=(val[{px[i],pv[i]}]-(nxt-lst)*(nxt-lst+1)/2)%MOD;
		
		v=val[{px[i],pv[i]}];
		if(v==0) zero[pv[i]]++;
		else rcnt[pv[i]]=rcnt[pv[i]]*v%MOD;
		
		st[{px[i],mzx}].erase(py[i]),st[{px[i],pv[i]}].insert(py[i]);
		
		sum=(sum+(zero[mzx]==0)*rcnt[mzx]+(zero[pv[i]]==0)*rcnt[pv[i]])%MOD;
		ar[px[i]][py[i]]=pv[i];
		cout<<((tot*mul-sum)%MOD+MOD)%MOD<<'\n';
	}
	return 0;
}
```
