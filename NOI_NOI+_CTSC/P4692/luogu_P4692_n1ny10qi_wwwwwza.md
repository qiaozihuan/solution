思路不难，细节有点多。

正难则反，对于每个数 $x$，考虑什么时候没有贡献。当每个序列都没选到 $x$ 的时候才会有贡献，用 set 维护每一个序列中数值为 $x$ 的下标。

注意判一下一个序列都是一种数值的情况。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e5+5;
const int mod=19260817;
int n,m,len[N],x,y,z,idx=0,tot=0,sum=1,ans=0;
int w[N];
map<int,int>mp[N],res,zero;
set<int>s[N];
vector<int>g[N],num[N],ve;
int ksm(int a,int b){
	int sum=1;
	while(b){
		if(b&1)sum=sum*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return sum;
}
signed main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%lld",&len[i]);
		sum=sum*(((len[i]+1)*len[i]/2)%mod);
		sum%=mod;
	}
	for(int i=1;i<=n;i++){
		g[i].push_back(0);
		for(int j=1;j<=len[i];j++){
			scanf("%lld",&x);
			if(!res[x]){
				res[x]=sum;
				ve.push_back(x);
			}
			if(!mp[i][x]){
				mp[i][x]=++idx;
				num[i].push_back(x);
			}
			s[mp[i][x]].insert(j);
			g[i].push_back(x);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=0;j<num[i].size();j++){
			res[num[i][j]]=res[num[i][j]]*ksm(((len[i]+1)*len[i]/2)%mod,mod-2)%mod;
			int pos=mp[i][num[i][j]],lst=0;
			for(set<int>::iterator it=s[pos].begin();it!=s[pos].end();it++){
				int cnt=*it-lst-1;
				lst=*it;
				w[pos]+=cnt*(cnt+1)/2;
				w[pos]%=mod;
			}
			int cnt=len[i]-lst;
			w[pos]+=cnt*(cnt+1)/2;
			w[pos]%=mod;
			if(w[pos]==0)zero[num[i][j]]++;
			else res[num[i][j]]*=w[pos],res[num[i][j]]%=mod;
		}
	}
	for(int i=0;i<ve.size();i++){
		ans=ans+sum-res[ve[i]]*(zero[ve[i]]==0)+mod;
		ans%=mod;
	}
	printf("%lld\n",ans);
	while(m--){
		scanf("%lld%lld%lld",&x,&y,&z);
		if(g[x][y]==z){
			printf("%lld\n",ans);
			continue;
		}
		int pos=mp[x][g[x][y]];
		set<int>::iterator it=s[pos].lower_bound(y);
		set<int>::iterator ii=s[pos].end();ii--;
		int l,r;
		if(it!=s[pos].begin()){
			it--;
			l=*it;
			it++;
		}else l=0;
		if(it!=ii){
			it++;
			r=*it;
			it--;
		}else r=len[x]+1;
		s[pos].erase(y);
		
		ans-=(sum-res[g[x][y]]*(zero[g[x][y]]==0));
		ans=(ans+mod)%mod;
		if(w[pos]==0)zero[g[x][y]]--;
		else res[g[x][y]]=res[g[x][y]]*ksm(w[pos],mod-2)%mod;
		w[pos]=w[pos]-(y-l-1)*(y-l)/2-(r-y-1)*(r-y)/2+(r-l-1)*(r-l)/2;
		if(w[pos]==0)zero[g[x][y]]++;
		else res[g[x][y]]=res[g[x][y]]*w[pos]%mod;
		ans+=(sum-res[g[x][y]]*(zero[g[x][y]]==0));
		ans=(ans+mod)%mod;
		
		if(!res[z]){
			res[z]=sum;
			ve.push_back(z);
		}
		if(!mp[x][z]){
			mp[x][z]=++idx;
			w[mp[x][z]]=((len[x]+1)*len[x])/2;
		}
		g[x][y]=z;
		pos=mp[x][z];
		s[pos].insert(y);
		it=s[pos].lower_bound(y);
		ii=s[pos].end();ii--;
		if(it!=s[pos].begin()){
			it--;
			l=*it;
			it++;
		}else l=0;
		if(it!=ii){
			it++;
			r=*it;
			it--;
		}else r=len[x]+1;
		ans-=(sum-res[g[x][y]]*(zero[g[x][y]]==0));
		ans=(ans+mod)%mod;
		if(w[pos]==0)zero[g[x][y]]--;
		else res[g[x][y]]=res[g[x][y]]*ksm(w[pos],mod-2)%mod;
		w[pos]=w[pos]+(y-l-1)*(y-l)/2+(r-y-1)*(r-y)/2-(r-l-1)*(r-l)/2;
		if(w[pos]==0)zero[g[x][y]]++;
		else res[g[x][y]]=res[g[x][y]]*w[pos]%mod;
		ans+=(sum-res[g[x][y]]*(zero[g[x][y]]==0));
		ans=(ans+mod)%mod;
		printf("%lld\n",ans);
	}
	return 0;
}
```
