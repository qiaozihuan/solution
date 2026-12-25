细节 dick。。。

### 题意：

要求在一个主旋律串 $A$ 中查找模式旋律串 $B$ 的所有出现位置。关键点在于：两个旋律串被认为是等价的，当它们满足相同的相对大小关系。

具体来说，对于两个长度相同的序列 $X$ 和 $Y$，它们等价当且仅当：

- 对于任意 $i,j$，$x_i = x_j$ 当且仅当 $y_i = y_j$；

- 对于任意 $i,j$，$x_i < x_j$ 当且仅当 $y_i < y_j$；

- 对于任意 $i,j$，$x_i > x_j$ 当且仅当 $y_i > y_j$。

### 思路：

对于位置 $i$，要判断以 $i$ 结尾的长度为 $m$ 的子串是否与 $B$ 等价，只需要检查该子串中每个位置相对于当前位置的相对大小关系是否与 $B$ 中对应位置的相对大小关系一致。

这样，我们就不难想到 [KMP 算法](https://oi-wiki.org/string/kmp/)。但是要注意，这题并不是板子题，我们不是直接比较字符是否相等，而是比较相对大小关系是否一致。

说到这，代码大致就可以写出来了。总体时间复杂度为 $\mathcal{O}((n+m)\times s)$，其中 $n$ 是主串长度，$m$ 是模式串长度，$s$ 是数值范围。

### 代码：
```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long//#define ll long long你值得拥有
using namespace std;
const int maxn=100005,maxm=25005,S=25;
ll n,m,s,a[maxn],b[maxm],le_b[maxm],eq_b[maxm],gr_b[maxm],nxt[maxm],pref_b[maxm+1][S+1],pref_a[maxn+1][S+1];
vector <ll> ans;
void init_pref(ll arr[],ll len,ll pref[][S+1])
{
    for(ll i=0;i<=len;i++)
    {
        for(ll x=1;x<=s;x++)
        {
            if(i==0)
			pref[i][x]=0;
            else
			pref[i][x]=pref[i-1][x]+(arr[i-1]==x);
        }
    }
}
ll get_less(ll pref[][S+1],ll l,ll r,ll val)
{
    ll sum=0;
    for(ll x=1;x<val;x++)
    sum+=pref[r][x]-pref[l][x];
    return sum;
}
int get_equal(ll pref[][S+1],ll l,ll r,ll val)
{
    return pref[r][val]-pref[l][val];
}
int main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);//cincout加速代码
    cin>>n>>m>>s;
    for(ll i=0;i<n;i++)
    cin>>a[i];
    for(ll i=0;i<m;i++)
    cin>>b[i];
    for(ll i=0;i<m;i++)
    {
        le_b[i]=0,eq_b[i]=0,gr_b[i]=0;
        for(ll j=0;j<i;j++)
        {
            if(b[j]<b[i])
			le_b[i]++;
            else if(b[j]==b[i])
			eq_b[i]++;
            else
			gr_b[i]++;
        }
    }
    init_pref(b,m,pref_b),nxt[0]=-1;
	ll i=0,j=-1;
    while(i<m)
    {
        if(j==-1)
        nxt[++i]=++j;
        else
        {
            ll lbj=le_b[j],ebj=eq_b[j],gbj=gr_b[j],lbi=get_less(pref_b,i-j,i,b[i]),ebi=get_equal(pref_b,i-j,i,b[i]),gbi=j-lbi-ebi;
            if(lbj==lbi&&ebj==ebi&&gbj==gbi)
            nxt[++i]=++j;
            else
            j=nxt[j];
        }
    }
    init_pref(a,n,pref_a),i=0,j=0;
    while(i<n)
    {
        if(j==-1)
        i++,j=0;
        else if(j<m)
        {
            ll lbj=le_b[j],ebj=eq_b[j],gbj=gr_b[j],la=get_less(pref_a,i-j,i,a[i]),ea=get_equal(pref_a,i-j,i,a[i]),ga=j-la-ea;
            if(lbj==la&&ebj==ea&&gbj==ga)
            i++,j++;
            else
            j=nxt[j];
        }
        if(j==m)
        ans.push_back(i-m+1),j=nxt[j];
    }
    cout<<ans.size()<<"\n";
    for(auto pos:ans)
    cout<<pos<<"\n";
    return 0;
}
```
