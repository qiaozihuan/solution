[link](https://luogu.com.cn/problem/P15477)

# Solution

注：默认字符串的第 $-1$ 和第 $n$ 位是 $0$，定义 $n$ 是字符串长度，下标从 $0$ 开始。

如果字符串一开始就是全 $0$，那这个宇宙肯定没了，输出 `DIES`。

设在第 $i$ 次演化后，第 $j$ 位是 $s_{i,j}$。

我们从题目可知，第 $i$ 次演化后的偶数位只依赖奇数位，奇数位只依赖偶数位，唯一一个从有到无的字符串就是 $10101010\dots101$，这样奇数位依赖的偶数位都是 $1$，下一次就会变成 $0$，偶数位依赖的奇数位都是 $0$，下一次就会变成 $1$。这样的字符串长度是 $n=2k+1$，其中 $k$ 是正整数。原因：有 $k$ 对 $10$ 字符串，剩下一个 $1$。所以 $n$ 是奇数是宇宙才会没掉，是偶数就一定不会。

到这里，我们可以知道一个结论：$s_{i,j}=s_{i-2,j-2} \operatorname{xor} s_{i-2,j+2}$。

:::info[证明]
由题，$s_{i,j}=s_{i-1,j-1} \operatorname{xor} s_{i-1,j+1}$，

同理，$s_{i-1,j-1}=s_{i-2,j-2} \operatorname{xor} s_{i-2,j}$，

同理，$s_{i-1,j+1}=s_{i-2,j} \operatorname{xor} s_{i-2,j+2}$，

则 $s_{i,j}=s_{i-2,j-2} \operatorname{xor} s_{i_2,j} \operatorname{xor} s_{i-2,j} \operatorname{xor} s_{i-2,j+2}$，

因为 $x \operatorname{xor} x=0$，所以 $s_{i,j}=s_{i-2,j-2} \operatorname{xor} s_{i-2,j+2}$，


证毕。
:::

所以，我们可以可以把奇数位，偶数位的任何一个提出来，把它不演化得到的字符串放到一边，演化一次的放到一边，这样覆盖了所有这样的可能，因为不演化的放到一边后 $j-2$ 变成了 $k-1$，$j$ 变成了 $k$，$j+2$ 变成了 $k+1$，又可以继续提了，演化奇数次和演化偶数次是两个独立情况。

所以我们可以用分治来解决这一题。

# Code

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef char ch;
typedef string str;
typedef double db;
typedef __int128 i128;
const ll inf=9e18,maxn=2e6+1;
const i128 Inf=1e35;
ll t;
char s[maxn],tmp[maxn];
bool solve(ll l,ll r)
{
    bool fl=0;
    for(int i=l;i<=r;i++)
    {
        if(s[i]==1)
        {
            fl=1;
            break;
        }
    }
    if(!fl) return 0;
    if((r-l+1)%2==0) return 1;
    ll m,cnt=0;
    for(int i=l+1;i<=r;i+=2) tmp[cnt++]=s[i];
    m=l+cnt-1;
    for(int i=l+1;i<=r;i+=2) tmp[cnt++]=s[i-1]^s[i+1];
    r=l+cnt-1;
    for(int i=0;i<cnt;i++) s[l+i]=tmp[i];
    return solve(l,m)|solve(m+1,r);
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
  	cin>>t;
    while(t--)
    {
        cin>>s;
        ll l=strlen(s);
        for(int i=0;i<l;i++) s[i]-='0';
        cout<<(solve(0,l-1)?"LIVES":"DIES")<<"\n";
    }
}
```
:::

# Note

因为分治之后两个情况是独立的，所以可以用逻辑或 `||` 代替按位或 `|`，因为我们只需要一个成立就可以，不需要管第二个，所以用逻辑或是可以的，还可以从上面的代码的 144ms 变成 83ms。
