首先不难发现，一定有单个字符的合法方案，称为集合 $S$。然后，我们需要找出其他合法 $t$ 的一些性质。

- 性质 $1$：若 $c\in t$，则 $c\in S$。\
  证明：每出现一次 $t$ 就会出现一次 $c$，所以 $t$ 的出现次数一定不超过 $c$ 的出现次数，所以要使得 $f(t)$ 最大，就要使得 $f(c)$ 最大，即 $c\in S$。
- 性质 $2$：$t$ 中不存在两个一样的字符。\
  证明：若 $c$ 出现了 $x$ 次，则 $t$ 的第一个 $c$ 只能有 $f(c)-x+1$ 种可取的点，所以 $f(t)\le f(c)-x+1<f(c)$。

那么我们枚举 $op\in S$，然后尽可能地向两边扩展，满足扩展一位后所有字符串仍相同。\
那么最多扩展多少次呢？我们知道，$f(op)\ge\frac{L}{\Sigma}$，于是最近的两个 $op$ 相隔 $\le\frac{L}{f(op)}\le\Sigma$，于是只需要扩展 $\Sigma$ 位，其中 $L$ 为区间长度，$\Sigma$ 为字符集大小。\
判断字符串相同，想到 hash。预处理 $hsh_{op,i,j}$ 表示 $op$ 出现第 $i$ 次的地方向右扩展 $j$ 次的 hash 值，那么就只需要判断一个区间的数是否相等。记录 $pre_{op,i,j}$ 等于最大的 $k$ 使得 $hsh_{op,i,j}\neq hsh_{op,k,j}$，则只需要判断 $pre_{op,r,j}<l$ 即可。向左扩展同理。\
时间复杂度：$O(\Sigma^2q)$，空间复杂度：$O(\Sigma n)$，由于巨大的时限能过。\
实现时还需要注意一些细节，详见代码。
```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
using namespace std;
const int N=5e5+5,base=91;
char c[N];
int n,q,s[N][26];//前缀和，找最大的 f(t)
int pre[N][26],nxt[N][26];//向右、左第一个 op
struct Node{
    vector<int>pre;
    vector<ull>hsh;
    void init(){
        if(pre.empty()) return ;//下面调用了 pre[0]，不加会 RE
        pre[0]=-1;
        for(int i=1;i<hsh.size();i++)
            if(hsh[i]!=hsh[i-1]) pre[i]=i-1;
            else pre[i]=pre[i-1];
    }
    bool check(int l,int r){
        return pre[r]<l;
    }
}a[27][27],b[27][27];//向左、右扩展
int solve(int l,int r){
    int x=0;
    for(char i=0;i<26;i++) x=max(x,s[r][i]-s[l-1][i]);
    int ans=0;
    for(int op=0;op<26;op++){
        if(s[r][op]-s[l-1][op]<x) continue ;
        int L=nxt[l][op],R=pre[r][op],ls,rs;
        for(rs=1;rs<=r-R&&a[op][rs].check(s[L][op]-1,s[R][op]-1);rs++);//r-R 是为了防止用了区间外的字符
        for(ls=1;ls<=L-l&&b[op][ls].check(s[L][op]-1,s[R][op]-1);ls++);//L-l 同理
        ans=max(ans,rs+ls-1);
    }
    return ans;
}
void init(){
    for(int i=1;i<=n;i++) c[i]-='a';
    int pos[26]={};
    for(int i=1;i<=n;i++) pos[c[i]]=i,pre[i][c[i]]=pos[c[i]];
    for(int j=0;j<26;j++)
        for(int i=1;i<=n;i++)
            if(!pre[i][j]) pre[i][j]=pre[i-1][j];
    memset(pos,0,sizeof(pos));
    for(int i=n;i>=1;i--) pos[c[i]]=i,nxt[i][c[i]]=pos[c[i]];
    for(int j=0;j<26;j++)
        for(int i=n;i>=1;i--)
            if(!nxt[i][j]) nxt[i][j]=nxt[i+1][j];
    for(int j=0;j<26;j++){
        vector<int>pos;
        for(int i=1;i<=n;i++)
            if(c[i]==j) pos.push_back(i);
        for(int k=0;k<26;k++)
            a[j][k].pre.resize(pos.size()),a[j][k].hsh.resize(pos.size());
        for(int i=0;i<pos.size();i++) a[j][0].hsh[i]=c[pos[i]];
        for(int k=1;k<26;k++){
            for(int i=0;i<pos.size();i++)
                if(pos[i]+k<=n) a[j][k].hsh[i]=a[j][k-1].hsh[i]*base+c[pos[i]+k];//计算 hash
            a[j][k].init();
        }
        for(int k=0;k<26;k++)
            b[j][k].pre.resize(pos.size()),b[j][k].hsh.resize(pos.size());
        for(int i=0;i<pos.size();i++) b[j][0].hsh[i]=c[pos[i]];
        for(int k=1;k<26;k++){
            for(int i=0;i<pos.size();i++)
                if(pos[i]-k>=1) b[j][k].hsh[i]=b[j][k-1].hsh[i]*base+c[pos[i]-k];//不加 if 会 RE
            b[j][k].init();
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=0;j<26;j++) s[i][j]=s[i-1][j];
        s[i][c[i]]++;
    }
}
signed main(){
    scanf("%d%d %s",&n,&q,c+1);
    init();
    while(q--){
        int l,r;
        scanf("%d%d",&l,&r);
        cout<<solve(l,r)<<'\n';
    }
    return 0;
}
```
