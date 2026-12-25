感觉很牛的一个题。

我的做法比较唐，建议阅读楼上楼下更简洁的做法。

首先考虑没有绝对众数的情况。

不难想到将所有字母升序之后，将第 $i(1\le i\le \left\lceil\dfrac n2\right\rceil)$ 个和第 $i+\left\lceil\dfrac n2\right\rceil$ 个匹配，这样一定是不会匹配上相同的字母的（因为如果是相同的字母那么这个字母就得是绝对众数了）。而且是一定有解的。

然后考虑存在绝对众数的情况。

我们一定是希望可以规约到上一种情况的。

假设绝对众数出现了 $c$ 次，那么非众数的字母只有 $n-c$ 个。

如果我们尽可能地按上一种情况将众数字母和其他字母一一配对，那么必然会剩下有 $c-(n-c)+1=2c-n+1$ 个众数字母和同一个其他字母匹配。

为了避免过多的回文可能，我们考虑用众数子序列的一个长度为 $2c-n+1$ 的子段匹配。

那么我们可以钦定第一个非众数字母和哪个长度为 $2c-n+1$ 的众数序列子段匹配，只要保证这个非众数字母不恰好在子段下标中间即可。

然后就不难发现两种无解情况：
- $c=n$；
- $c+1=n$ 且 $s$ 回文。

于是就做完了。

进行一个赛时的史山代码展示：
```cpp
#include<bits/stdc++.h>
using namespace std;

string s;
vector<vector<int>>ans;
pair<int,int>a[100005];
int n,b[35],maxs,f[100005];

bool ispalin(string t)
{
    string k=t;
    reverse(k.begin(),k.end());
    return k==t;
}

void sol()
{
	cin>>n>>s;
	memset(b,0,sizeof(b));
	maxs=0;
	ans.clear();
	for(int i=0;i<n;i++) maxs=max(maxs,++b[s[i]-97]),f[i+1]=0;
	if(maxs*2>n)//存在绝对众数的情况
	{
        if(maxs==n||maxs+1==n&&ispalin(s))
        {
            puts("Shuiniao");
            return;
        }//无解情况
        char c;
        for(int i=0;i<26;i++)
        {
            if(b[i]==maxs)
            {
                c=i+97;
                break;
            }
        }
        s=' '+s;
        vector<int>v;
        for(int i=1;i<=n;i++)
        {
            if(s[i]==c)
            {
                f[i]=1;
                v.push_back(i);
            }
        }
        int l=0,r=maxs*2-n,p=1;
        while(f[p]) p++;
        int pos=lower_bound(v.begin(),v.end(),p)-v.begin();
        while(pos-l==r-pos+1) l++,r++;//寻找符合要求的众数序列的子段
        // cerr<<"D: "<<l<<','<<r<<' '<<p<<' '<<pos<<endl;
        for(int i=0;i<l;i++) f[v[i]]=0;
        for(int i=r+1;i<v.size();i++) f[v[i]]=0;
        vector<int>v0;
        for(int i=l;i<=r;i++) v0.push_back(v[i]);
        v0.push_back(p);
        f[p]=1;
        ans.push_back(v0);
        int m=0;
        for(int i=1;i<=n;i++)
        {
            if(f[i]) continue;
            a[++m]={s[i],i};
        }
        sort(a+1,a+m+1);
		for(int i=1;i+m/2<=m;i++)
		{
            if(i+m/2==m&&(m&1)) break;
			v0.clear();
			v0.push_back(a[i].second);
			v0.push_back(a[i+m/2].second);
            ans.push_back(v0);
		}
        if(m&1) ans[1].push_back(a[m].second);//特判奇数个的情况，下同
	}
	else
	{
		for(int i=0;i<n;i++) a[i+1]={s[i],i+1};
		sort(a+1,a+n+1);
		for(int i=1;i+n/2<=n;i++)
		{
            if(i+n/2==n&&(n&1)) break;
			vector<int>v;
			v.push_back(a[i].second);
			v.push_back(a[i+n/2].second);
            ans.push_back(v);
		}
		if(n&1) ans[0].push_back(a[n].second);
	}
    printf("Huoyu\n%d\n",ans.size());
    for(auto i:ans)
    {
        printf("%d ",i.size());
        sort(i.begin(),i.end());
        for(auto j:i) printf("%d ",j);
        puts("");
    }
}

int main()
{
	// freopen("anti.in","r",stdin);
	// freopen("anti.out","w",stdout);
	ios::sync_with_stdio(0);
	int c,t;
	cin>>c>>t;
	while(t--) sol();
	return 0;
}
```
