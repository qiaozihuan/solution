## 前言

这题数据范围写的啥啊，该有的一点没有。

需要看数据范围的可以去第一篇题解，写的很详细。

## Description

题面已足够简洁。

## Solution

我们只考虑 $N\ge M$ 的情况，否则可以将所有字符串翻转并交换 $N$ 和 $M$ 得到等价问题。

不难发现，拼接后得到的字符串结构是固定的，大致如下：

$$
{\color{red}s_1\ldots s_{k}}{\color{blue}s_{k+1}\ldots s_{n}t_1\ldots t_m}
$$

其中 $s\in S_i$，$t\in T_j$，红色蓝色分割了字符串前半和后半。

我们发现对于一个合法的 $t$，其需要与 $s$ 的一段固定的后缀拼接，且循环移位后能得到 $s$ 的固定前缀。

这启发我们对每个 $s\in S$ 计算可能存在贡献的 $t$。

---

到了这里这个题就很显而易见了。

我们把 $s$ 的前半部分复制一遍拼接在一起，在其中匹配 $s$ 的后半部分，如果成功配对，则从这个位置往后的若干个位置是一个候选的 $t$。

注意匹配后需要去重。

---

最后扫一遍 $T$ 累加起来贡献就行了。

代码很好写。

## Code

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

const unsigned long long P1=131,P2=171;
const unsigned long long mod1=998244353,mod2=1e9+7;
unsigned long long pw1[40010],pw2[40010];

int n,m,lena,lenb;
string a[20010],b[20010];

unsigned long long hashv_1[20010],hashv_2[20010];
unsigned long long gethash1(int l,int r){return (hashv_1[r]-hashv_1[l-1]*pw1[r-l+1]%mod1+mod1)%mod1;}
unsigned long long gethash2(int l,int r){return (hashv_2[r]-hashv_2[l-1]*pw2[r-l+1]%mod2+mod2)%mod2;}
unsigned long long gethash1(string s){unsigned long long v=0;for(char c:s) v=(v*P1%mod1+c)%mod1;return v;}
unsigned long long gethash2(string s){unsigned long long v=0;for(char c:s) v=(v*P2%mod2+c)%mod2;return v;}

map<pair<unsigned long long,unsigned long long>,long long> mp;

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m>>lena>>lenb;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=m;i++) cin>>b[i];

    if(lena<lenb){
        for(int i=1;i<=n;i++) reverse(a[i].begin(),a[i].end());
        for(int i=1;i<=m;i++) reverse(b[i].begin(),b[i].end());
        swap(n,m),swap(lena,lenb),swap(a,b);
    }

    pw1[0]=pw2[0]=1;
    for(int i=1;i<=lena+lenb;i++) pw1[i]=pw1[i-1]*P1%mod1,pw2[i]=pw2[i-1]*P2%mod2;

    for(int p=1;p<=n;p++){
        string s=a[p].substr(0,(lena+lenb)/2);s+=s;s=' '+s;
        for(int i=1;i<=lena+lenb;i++){
            hashv_1[i]=(hashv_1[i-1]*P1%mod1+s[i])%mod1;
            hashv_2[i]=(hashv_2[i-1]*P2%mod2+s[i])%mod2;
        }
        string t=a[p].substr((lena+lenb)/2,lena);
        pair<unsigned long long,unsigned long long> hash_t={gethash1(t),gethash2(t)};

        set<pair<unsigned long long,unsigned long long> > tmp;
        for(int i=1;i<=(lena+lenb)/2;i++){
            pair<unsigned long long,unsigned long long> hash_tmp={gethash1(i,i+t.length()-1),gethash2(i,i+t.length()-1)};
            if(hash_t==hash_tmp) tmp.insert({gethash1(i+t.length(),i+lena-t.length()-1),gethash2(i+t.length(),i+lena-t.length()-1)});
        }
        for(auto x:tmp) mp[x]++;
    }

    long long ans=0;
    for(int p=1;p<=m;p++){
        pair<unsigned long long,unsigned long long> hash_t={gethash1(b[p]),gethash2(b[p])};
        if(mp.count(hash_t)) ans+=mp[hash_t];
    }
    cout<<ans<<"\n";
    
    # ifdef TakanashiHoshino
    cerr<<"\nUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\n";
    # endif
    return 0;
}
```
:::
