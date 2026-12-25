提供一个[马拉车](https://oi-wiki.org/string/manacher/)、[后缀数组](https://oi-wiki.org/string/sa/)、哈希的做法。
# 思路
考虑枚举 $k$，那么我们思考对于固定的 $k$ 如何求 $(i,j)$ 的方案数。\
记字符串 $S$ 翻转后得到的字符串为 $S'$。对于字符串 $t$ 的前缀 $t_{1 \dots k}$，记为 $T$。我们把输入的 $s$ 翻转（$s'$）。显然我们要在字符串 $s'$ 中找到 $T$ 的位置，例如：$s'$ 可能形如 $ATBTC$。根据题意：这个固定的 $k$ 对答案的贡献就是 $A$ 和 $B$ 的后缀中回文串的个数。
# 实现
复杂度似乎还是平方级别的，但是相对简洁了一些。
## Sub Problem 1：以一个下标结尾的回文串有多少
根据马拉车，容易求得对于一个中心，回文串的最长半径，可以直接通过前缀和加差分解决这个子问题。
## Sub Problem 2：$t$ 的每一个前缀在 $s'$ 中的出现位置 
根据后缀数组，一个字符串在另一个字符串中的出现位置在 $sa$ 中是连续的。那么：$k$ 每次向右移，这个 $t$ 的前缀出现位置在 $sa$ 中的区间是会不断缩紧的！

于是我们维护两个指针 $l$、$r$，$k$ 右移的时候不断更新 $l$，$r$（通过哈希直接看是否相等），进而更新这个 $k$ 对答案的贡献。\
故时间复杂度是后缀数组带来的 $O(n \log n)$。（据说 Z 函数亦可，可蒟蒻不会）。

# AC 代码
实现细节参见代码。
```cpp
#include<iostream>
#include<vector>
#include<algorithm>
#include<cstring>
#define debug cerr<<"  \033[1;31;40m"<<__LINE__<<"\033[0m\t"
#define ll long long
#define pii pair<int,int>
using namespace std;

const int N=2e6+5,P1=998244853,P2=1e9+23,base=233;
int pre1[N],pre2[N],pw1[N],pw2[N];//保险起见还是双模
int sa[N],rk[N],oldrk[N],cntt[N],id[N];

void initSA(string str){// 后缀数组SA
    int n=str.length()-1,m=128;
    for(int i=1;i<=n;i++)cntt[rk[i]=str[i]]++;
    for(int i=1;i<=m;i++)cntt[i]+=cntt[i-1];
    for(int i=n;i>=1;i--)sa[cntt[rk[i]]--]=i;

    for(int w=1;;w<<=1){
        int cur=0;
        for(int i=n-w+1;i<=n;i++)id[++cur]=i;
        for(int i=1;i<=n;i++)if(sa[i]>w)id[++cur]=sa[i]-w;

        memset(cntt,0,sizeof(cntt));
        for(int i=1;i<=n;i++)cntt[rk[i]]++;
        for(int i=1;i<=m;i++)cntt[i]+=cntt[i-1];
        for(int i=n;i>=1;i--)sa[cntt[rk[id[i]]]--]=id[i];

        memcpy(oldrk,rk,sizeof(rk));
        int p=0;
        for(int i=1;i<=n;i++){
            if(oldrk[sa[i]]==oldrk[sa[i-1]] && oldrk[sa[i]+w]==oldrk[sa[i-1]+w]){
                rk[sa[i]]=p;
            }else{
                rk[sa[i]]=++p;
            }
        }
        if((m=p)==n)break;
    }
}
string A,B,str;// str 是用来方便用哈希比较大小的
int n,m;

int f[N];
int cnt[N];//以i结尾的回文串数量
void manacher(){// 马拉车
    vector<int> tmps(N,0);
    string a;
    a.push_back('*');
    for(int i=1;i<=n;i++)a.push_back(str[i]),a.push_back('*');
    int len=a.length();
    f[0]=0;
    int t=0;
    for(int i=1;i<len;i++){
        if(i<=t+f[t])f[i]=min(t+f[t]-i,f[t-(i-t)]);
        while(i+f[i]+1<len && i-f[i]-1>=0 && a[i+f[i]+1]==a[i-f[i]-1])f[i]++;
        if(f[i]+i>f[t]+t)t=i;
    }
    for(int i=0;i<len;i++){// 差分算以每个下标结尾的回文串数
        tmps[i]++;
        tmps[i+f[i]+1]--;
    }
    for(int i=1;i<N;i++)tmps[i]+=tmps[i-1];
    for(int i=1;i<=n;i++)cnt[i]=tmps[2*i-1];
}
pii get(int L,int R){
    int ha1=pre1[R]-1LL*pre1[L-1]*pw1[R-L+1]%P1;ha1=(ha1%P1+P1)%P1;
    int ha2=pre2[R]-1LL*pre2[L-1]*pw2[R-L+1]%P2;ha2=(ha2%P2+P2)%P2;
    return {ha1,ha2};
}
bool same(int l1,int r1,int l2,int r2){return get(l1,r1)==get(l2,r2);}

int main(){
    pw1[0]=pw2[0]=1;
    for(int i=1;i<N;i++)pw1[i]=1LL*pw1[i-1]*base%P1,pw2[i]=1LL*pw2[i-1]*base%P2;
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>A>>B;
    n=A.length(),m=B.length();
    reverse(A.begin(),A.end());//注意翻转
    str=" "+A+" "+B;A=" "+A;B=" "+B;
    initSA(A);
    for(int i=1;i<str.length();i++)pre1[i]=(1LL*pre1[i-1]*base+str[i])%P1,pre2[i]=(1LL*pre2[i-1]*base+str[i])%P2;
    manacher();

    int L=1,R=n;
    ll sum=0;
    ll ans=0;
    for(int i=L;i<=R;i++)sum+=cnt[i-1];
    for(int i=1;i<=m;i++){//双指针更新
        while(L<=n && (sa[L]+i-1>n||!same(sa[L],sa[L]+i-1,n+2,n+1+i)))sum-=cnt[sa[L++]-1];
        while(R>=1 && (sa[R]+i-1>n||!same(sa[R],sa[R]+i-1,n+2,n+1+i)))sum-=cnt[sa[R--]-1];
        if(L>n || R<1)break;
        ans+=sum;
    }
    cout<<ans;
    return 0;
}
```
