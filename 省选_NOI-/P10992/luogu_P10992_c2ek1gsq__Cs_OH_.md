哈希好题。

首先注意到：如果存在长度为 $x$ 的同类子串，一定存在长度为 $x-1$ 的同类字串。这意味着可以二分答案。

问题变成查询有没有长度为 $x$ 的同类子串。只有同类字符的相对位置关系决定它是否是同类子串，考虑哈希。而相对的距离不随子串的位置而改变，方便维护。对相邻两个相同字符之间的距离做序列哈希，滑动窗口对 $S$ 和 $T$ 分别处理一遍，查询是否有相同的即可。

时间复杂度 $O(n\Sigma\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const ull mult=100207;
ll lena,lenb,a[100005],b[100005],lst[30],cnt[30],pos[30];
string aa,bb;
ll lsta[100005],nxta[100005];
ll lstb[100005],nxtb[100005];
ull hs[30],qp[100005];
unordered_set<ull> s;
ull cac(ll x)
{
	ull res=0;
	for(int i=1;i<=26;i++)
		if(cnt[i]) res^=hs[i]*mult+(pos[i]-x);
	return res;
}
void insa(ll x)
{
	s.clear();
	for(int i=1;i<=26;i++) cnt[i]=0,pos[i]=0,hs[i]=0;
	for(int i=1;i<=x;i++)
	{
		if(lsta[i]!=0) hs[a[i]]=hs[a[i]]*mult+(ull)(i-lsta[i]);
		if(cnt[a[i]]==0) pos[a[i]]=i;
		cnt[a[i]]++;
	}
	s.insert(cac(0));
	for(int i=x+1;i<=lena;i++)
	{
		if(lsta[i]>=i-x) hs[a[i]]=hs[a[i]]*mult+(ull)(i-lsta[i]);
		if(cnt[a[i]]==0) pos[a[i]]=i;
		cnt[a[i]]++;
		cnt[a[i-x]]--;
		if(nxta[i-x]<=i) hs[a[i-x]]=hs[a[i-x]]-qp[cnt[a[i-x]]-1]*(ull)(nxta[i-x]-(i-x));
		if(cnt[a[i-x]]==0) pos[a[i-x]]=0;
		else pos[a[i-x]]=nxta[i-x]; 
		s.insert(cac(i-x));
	}
}
bool chk(ll x)
{
	insa(x);
	for(int i=1;i<=26;i++) cnt[i]=0,pos[i]=0,hs[i]=0;
	for(int i=1;i<=x;i++)
	{
		if(lstb[i]!=0) hs[b[i]]=hs[b[i]]*mult+(i-lstb[i]);
		if(cnt[b[i]]==0) pos[b[i]]=i;
		cnt[b[i]]++;
	}
	if(s.count(cac(0))) return true;
	for(int i=x+1;i<=lenb;i++)
	{
		if(lstb[i]>=i-x) hs[b[i]]=hs[b[i]]*mult+(i-lstb[i]);
		if(cnt[b[i]]==0) pos[b[i]]=i;
		cnt[b[i]]++;
		cnt[b[i-x]]--;
		if(nxtb[i-x]<=i) hs[b[i-x]]=hs[b[i-x]]-qp[cnt[b[i-x]]-1]*(nxtb[i-x]-(i-x));
		if(cnt[b[i-x]]==0) pos[b[i-x]]=0;
		else pos[b[i-x]]=nxtb[i-x];
		if(s.count(cac(i-x))) return true;
	}
	return false;
}
int main()
{
	cin>>aa>>bb;
	lena=aa.length(),lenb=bb.length();
	aa="#"+aa+"#";
	bb="#"+bb+"#";
	qp[0]=1;
	for(int i=1;i<=max(lena,lenb);i++) qp[i]=qp[i-1]*mult;
	for(int i=1;i<=lena;i++) a[i]=aa[i]-'a'+1;
	for(int i=1;i<=lenb;i++) b[i]=bb[i]-'a'+1;
	for(int i=1;i<=lena;i++)
	{
		nxta[lst[a[i]]]=i;
		lsta[i]=lst[a[i]];
		lst[a[i]]=i;
	}
	for(int i=1;i<=26;i++) lst[i]=0;
	for(int i=1;i<=lenb;i++)
	{
		nxtb[lst[b[i]]]=i;
		lstb[i]=lst[b[i]];
		lst[b[i]]=i;
	}
	ll l=1,r=min(lena,lenb);
	while(l<r)
	{
		ll mid=(l+r+1)/2;
		if(chk(mid)) l=mid;
		else r=mid-1;
	}
	printf("%lld\n",l);
	return 0;
}
```
