首先，由于这是一个数字串，对于每一个段，令 $len=⌈n/k⌉$，显然对于每一段的长度，其只能为 $len$ 或 $len-1$，因为长度为 $len+1$ 的串一定大于所有长度为 $len$ 的串，则当我们平均分割时，可以使得最大的串最小。

对于这种思路，显然答案具有单调性，可以想到二分。那么可以很轻易地想到用后缀数组维护每个子串的字典序大小，然后可以二分每一个排名的字符串作为最大串能否成立，就是对于每一次切割，如果能切到长度为 $len$ 的串，也就是长度为 $len$ 的串大小不大于当前所钦定的串，就切到长度为 $len$，否则切到 $len-1$。

代码如下。
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=4e5+5;
int sa[N],cnt[N],rk[N<<1],oldrk[N<<1],id[N],n,w,len,m,k;
char s[N];
bool check(int x){
    int cur=0;
	for(int i=1;i<=len;i++,cur=0){
        for(int j=1;j<=k;j++){
            int p=(i+cur-1)%m+1;
            if(rk[p]<=x) cur+=len;
            else cur+=(len-1);
        }
        if(cur>=m) return 1;
    }
    return 0;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>k;cin>>(s+1);w=128;
	for(int i=1;i<=n;i++) s[i+n]=s[i];
	m=n;len=(n+k-1)/k;n<<=1;
	for(int i=1;i<=n;i++) cnt[rk[i]=s[i]]++;
	for(int i=1;i<=w;i++) cnt[i]+=cnt[i-1];
	for(int i=1;i<=n;i++) sa[cnt[s[i]]--]=i;
	for(int t=1,p=0,cur=0;t<=n;t<<=1,w=p,p=cur=0){
		for(int i=n-t+1;i<=n;i++) id[++cur]=i;
		for(int i=1;i<=n;i++) if(sa[i]>t) id[++cur]=sa[i]-t;
		memset(cnt,0,sizeof(cnt));
		for(int i=1;i<=n;i++) cnt[rk[i]]++;
		for(int i=1;i<=w;i++) cnt[i]+=cnt[i-1];
		for(int i=n;i>=1;i--) sa[cnt[rk[id[i]]]--]=id[i];
		p=0;
		for(int i=1;i<=n;i++) oldrk[i]=rk[i];
		for(int i=1;i<=n;i++){
			if(!(oldrk[sa[i]]==oldrk[sa[i-1]]&&oldrk[sa[i]+t]==oldrk[sa[i-1]+t])) p++;
			rk[sa[i]]=p;
		}
		if(p==n) break;
	}
	int l=1,r=n,ans=0;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid)) r=mid-1,ans=mid;
		else l=mid+1;
	}
	for(int i=0;i<len;i++) cout<<s[i+sa[ans]];
	return 0;
}
```
