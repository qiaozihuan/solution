:::info[前言]
>如果你记不起来哪句名言是谁说的，就说是我说的。
>——马克·吐温

因此

>哈希真好用。
>——马克·吐温
:::
设 $w_i$ 表示以 $i+1$ 开始的回文串个数，则显然答案为
$$
\sum w_ic_i
$$
其中 $c_i$ 表示 $i$ 结尾的 $t$ 的前缀的反串数量。

$w_i$ 的计算枚举中间点，然后二分+哈希，差分一下。对于 $c_i$，可以发现，若 $t$ 长度为 $j$ 的前缀的反串以 $i$ 结尾，则 $j-1$ 也以 $i$ 结尾，所以也可以二分+哈希。

时间复杂度 $O(n\log n)$。
:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
using namespace std;
const int N=1e6+5,base=7891;
string s,t;
int n,m,ans,w[N];
ull hsh1[N],hsh2[N],hsht[N],pw[N];
ull GetHash1(int r,int x){return hsh1[r]-hsh1[r-x]*pw[x];}
ull GetHash2(int l,int x){return hsh2[l]-hsh2[l+x]*pw[x];}
void init(){
    pw[0]=1;for(int i=1;i<=n;i++)pw[i]=pw[i-1]*base;
    for(int i=1;i<=n;i++) hsh1[i]=hsh1[i-1]*base+s[i];
    for(int i=n;i>=1;i--) hsh2[i]=hsh2[i+1]*base+s[i];
    for(int i=1;i<=m;i++) hsht[i]=hsht[i-1]+t[i]*pw[i-1];
    for(int i=1;i<=n;i++){
        int l,r,mid;
        l=0,r=min(i,n-i+1);
        while(l<=r) mid=(l+r)>>1,GetHash1(i,mid)==GetHash2(i,mid)?l=mid+1:r=mid-1;
        w[i-r]++,w[i]--;
        l=0,r=min(i,n-i);
        while(l<=r) mid=(l+r)>>1,GetHash1(i,mid)==GetHash2(i+1,mid)?l=mid+1:r=mid-1;
        w[i-r]++,w[i]--;
    }
}
int solve(){
    int ans=0;
    for(int i=1;i<=n;i++){
        w[i]+=w[i-1];
        int l=0,r=min(i,m),mid;
        while(l<=r) mid=(l+r)>>1,GetHash1(i,mid)==hsht[mid]?l=mid+1:r=mid-1;
        ans+=w[i]*r;
    }
    return ans;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>s,n=s.size(),s=' '+s;
    cin>>t,m=t.size(),t=' '+t;
    init();
    cout<<solve()<<'\n';
    return 0;
}
```
:::
