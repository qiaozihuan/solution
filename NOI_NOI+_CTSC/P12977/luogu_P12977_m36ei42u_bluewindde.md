注意到回文子串只有 $O(n)$ 种，使用 PAM 找出所有回文子串并统计答案。

对于 PAM 上的每个节点 $i$（不考虑奇偶回文树的根），需要求出：

- $len_i$ 表示它对应的回文子串的长度；
- $occ_i$ 表示它对应的回文子串的出现次数；
- $sst_i$ 表示它对应的回文子串每一次出现在区间 $[l, l+len_i-1]$ 时，$l-1$ 之和；
- $num_i$ 表示它对应的回文子串中，字符 $\texttt{?}$ 的出现次数；
- $sum_i$ 表示它对应的回文子串中，字符 $\texttt{?}$ 出现的位置的下标之和。

答案即为 $sst_i \cdot num_i + occ_i \cdot sum_i$ 之和。

对 Fail 树子树求和可以得到 $occ_i$ 和 $sst_i$。

建 PAM 时，将 $num_i, sum_i$ 转移到儿子。如果转移的边是字符 $\texttt{?}$，要让 $num$ 加二，$sum$ 加 $len+1$。特别地，从奇回文树根转移到其儿子时，$num, sum$ 都只能加一。

直接开二维数组存 PAM 会被卡空间，`map` 也会被卡空间，需要将每个点的儿子存进 `vector<pair<char, int>>`，查询儿子时暴力查找。

时间复杂度 $O(n \sum)$，空间复杂度 $O(n)$，其中 $\sum$ 是字符集大小。

```cpp
#include<iostream>
#include<vector>
#include<map>

using namespace std;

typedef long long i64;
typedef __int128 i128;

static inline ostream& operator<<(ostream &os,i128 x){
    static char sta[40];
    int tail=0;
    while(x){
        sta[++tail]=char(x%10);
        x/=10;
    }
    while(tail)
        os.put(sta[tail--]^48);
    return os;
}

int n;
char a[5000005];

int cnt=-1,now=1,cur;
vector<pair<char,int>>tr[5000005];
int len[5000005];
int fail[5000005];
int occ[5000005]; // the number of this string
i64 sst[5000005]; // the sum of indices of the start point of this string over all occurrences
int num[5000005]; // the number of `?`
i64 sum[5000005]; // the sum of indices over all occurrences of `?`
static inline int acquire(int p,char c){
    for(auto x:tr[p])
        if(x.first==c)
            return x.second;
    return 0;
}
static inline int allo(int x){
    len[++cnt]=x;
    return cnt;
}
static inline void init(){
    allo(0);
    allo(-1);
    fail[0]=1;
}
static inline int get(int p){
    while(a[now-len[p]-1]!=a[now])
        p=fail[p];
    return p;
}
static inline void insert(){
    int p=get(cur);
    char c=a[now];
    cur=acquire(p,c);
    if(!cur){
        int q=allo(len[p]+2);
        fail[q]=acquire(get(fail[p]),c);
        num[q]=num[p];
        sum[q]=sum[p]+num[p];
        if(c=='?'){
            if(p==1){
                ++num[q];
                ++sum[q];
            }else{
                num[q]+=2;
                sum[q]+=len[q]+1;
            }
        }
        tr[p].push_back({c,q});
        cur=q;
    }
    ++occ[cur];
    sst[cur]+=now-len[cur];
    ++now;
}

// int fa[5000005];
// static inline void print(int x){
//     vector<char>vec;
//     while(x>1){
//         for(auto p:tr[fa[x]])
//             if(p.second==x)
//                 vec.push_back(p.first);
//         x=fa[x];
//     }
//     cerr<<"[";
//     if(x==1){
//         for(int i=0;i+1<(int)vec.size();++i)
//             cerr<<vec[i];
//         for(int i=(int)vec.size();~i;--i)
//             cerr<<vec[i];
//     }else{
//         for(int i=0;i<(int)vec.size();++i)
//             cerr<<vec[i];
//         for(int i=(int)vec.size();~i;--i)
//             cerr<<vec[i];
//     }
//     cerr<<"]";
// }

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n;
    init();
    for(int i=1;i<=n;++i){
        cin>>a[i];
        insert();
    }
    for(int i=cnt;i>1;--i){
        occ[fail[i]]+=occ[i];
        sst[fail[i]]+=sst[i]+occ[i]*(len[i]-len[fail[i]]);
    }
    i128 ans=0;
    // for(int i=0;i<=cnt;++i)
    //     for(auto p:tr[i])
    //         if(p.second)
    //             fa[p.second]=i;
    for(int i=2;i<=cnt;++i)
        if(2*num[i]>=len[i]){
            // print(i);
            // cerr<<" "<<sst[i]<<"*"<<num[i]<<"+"<<occ[i]<<"*"<<sum[i]<<" = "<<sst[i]*num[i]+occ[i]*sum[i]<<endl;
            ans+=(i128)sst[i]*num[i]+(i128)occ[i]*sum[i];
        }
    cout<<ans<<endl;
    return 0;
}
```
