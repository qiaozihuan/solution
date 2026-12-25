求点赞 qwq！

## 思路

容易发现 $k$ 越大，要求越高，并且如果存在长度为 $k$ 的字串 $s',t'$ 满足要求，那么对于所有 $x\le k$，存在长度为 $x$ 的字串 $s',t'$ 满足要求。

所以考虑二分。假设二分了一个答案 $k$。

发现我们必须会枚举长度为 $k$ 的区间，这东西已经至少需要 $O(n)$ 了。

那我们就得 $O(1)$ 或者 $O(\log n)$ 判断两个字串是否为同类串。

$O(1)$ 判断的话，我们想到哈希。

但是这个哈希不是正常的哈希。

容易发现，我们只关注每个字母出现的相对位置。

相对位置，那么就考虑以一个东西为基准，把相对位置的因素放到哈希里面。

但是还要注意字母，得把字母的因素放到哈希里面。

所以可以想到，对于一个长度为 $l$ 的字符串 $s$，定义哈希函数：

$$
f(s)=\sum_{i=1}^l=c\times b^{l-i}\pmod m
$$

其中，对于 $i\in[1,l]$，找到与 $s_i$ 相同的前面的最近一个 $s_j$，定义 $c=i-j$。特别的，没有这样的 $s_j$，则 $c=o$。

$o$ 是一个特殊值，随便是啥都行。

滑动窗口，然后判断用上面定义的哈希维护即可。

至于为啥要滑动窗口，因为你要实时维护字串中每个字母的最前的位置，它的 $c=o$。

## 代码

时间复杂度 $O(n\log n)$，常数大，因为用了 `unordered_map`。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+10,inf=1145141,mod=9999999967,mod2=9999999937,b=34702191,b2=38402345;
string s,t;
int l,r,ans,n,m,last[26],pres[N],nxts[N],pret[N],nxtt[N],bs[N],bs2[N],v[N],h,h2;
map<pair<int,int>,int> mp;
void init(){
	for(int i=1;i<=n;i++)pres[i]=last[s[i]-'a'],nxts[last[s[i]-'a']]=i,last[s[i]-'a']=i;
	for(int i=0;i<26;i++)last[i]=0;
	for(int i=1;i<=m;i++)pret[i]=last[t[i]-'a'],nxtt[last[t[i]-'a']]=i,last[t[i]-'a']=i;
}
bool ch(int k){
	mp.clear(),h=h2=0;
	for(int i=1;i<=k;i++){
		v[i]=(pres[i]?i-pres[i]:inf),
		h=(h+v[i]*bs[k-i]%mod)%mod,
		h2=(h2+v[i]*bs2[k-i]%mod2)%mod2;
	}
	mp[{h,h2}]=1;
	for(int l=2;l+k-1<=n;l++){
		int r=l+k-1;
		v[r]=(pres[r]>=l)?(r-pres[r]):inf,h=(h-v[l-1]*bs[k-1]%mod+mod)%mod,h2=(h2-v[l-1]*bs2[k-1]%mod2+mod2)%mod2;
		if(nxts[l-1]!=0&&nxts[l-1]<=r-1)h=((h-v[nxts[l-1]]*bs[r-1-nxts[l-1]]+inf*bs[r-nxts[l-1]-1])%mod+mod)%mod,h2=((h2-v[nxts[l-1]]*bs2[r-1-nxts[l-1]]+inf*bs[r-nxts[l-1]-1])%mod2+mod2)%mod2,v[nxts[l-1]]=inf;
		h=(h*b+v[r])%mod,h2=(h2*b2+v[r])%mod2,mp[{h,h2}]=1;
	}
	h=h2=0;
	for(int i=1;i<=k;i++){
		v[i]=(pret[i]?i-pret[i]:inf),
		h=(h+v[i]*bs[k-i]%mod)%mod,
		h2=(h2+v[i]*bs2[k-i]%mod2)%mod2;
	}
	if(mp[{h,h2}])return 1;
	for(int l=2;l+k-1<=m;l++){
		int r=l+k-1;
		v[r]=(pret[r]>=l)?(r-pret[r]):inf,h=(h-v[l-1]*bs[k-1]%mod+mod)%mod,h2=(h2-v[l-1]*bs2[k-1]%mod2+mod2)%mod2;
		if(nxtt[l-1]!=0&&nxtt[l-1]<=r-1)h=((h-v[nxtt[l-1]]*bs[r-1-nxtt[l-1]]+inf*bs[r-nxtt[l-1]-1])%mod+mod)%mod,h2=((h2-v[nxtt[l-1]]*bs2[r-1-nxtt[l-1]]+inf*bs[r-nxtt[l-1]-1])%mod2+mod2)%mod2,v[nxtt[l-1]]=inf;
		h=(h*b+v[r])%mod,h2=(h2*b2+v[r])%mod2;
		if(mp[{h,h2}])return 1;
	}
	return 0;
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	bs[0]=bs2[0]=1;
	for(int i=1;i<N;i++)bs[i]=bs[i-1]*b%mod,bs2[i]=bs2[i-1]*b2%mod2;
	cin>>s>>t,s=" "+s,t=" "+t,n=s.size()-1,m=t.size()-1,r=min(n,m),init();
	while(l<=r){
		int mid=l+r>>1;
		if(ch(mid))ans=mid,l=mid+1;
		else r=mid-1;
	}
	cout<<ans;
} 
```
