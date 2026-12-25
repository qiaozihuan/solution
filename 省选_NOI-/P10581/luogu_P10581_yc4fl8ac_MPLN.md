非常经典的 KMP+DP。

参考 KMP 的匹配，我们设 $f_{i,j,k}$ 表示考虑了最终字符串的前 $i$ 位，目前最长与模式串 $S$ 前缀相同的后缀长度为 $j$（与 KMP 相同），然后文本串已经出现了 $k$ 次 $S$，此时有多少种字符串。

转移到 $f_{i+1}$ 的时候只需要枚举下一位是什么字母即可，对 $j$ 这一维的转移直接结合原来的 $j$、当前字符 $c$ 和预处理好的 nxt 数组跑 KMP 的匹配部分。

为什么可以这么做？我们观察 KMP 的本质，求出最长匹配后缀之和原**来的匹配长度**与**当前字符**有关，这也是我们这样设计状态的原因。

记得特判匹配完了的情况，就是 $f_{i+1,nxt_{lenS},k+1}\gets f_{i,lenS-1,k}$，且当前字符也匹配。

接着容易发现 $i\le 10^9$，$j\le 30$，$k\le 2$。并且关键性质是满足 $dp_{i+1}$ 只从 $dp_{i}$ 转移，且与 $i$ 具体是多少没有关系。那么搞个矩阵存 $j,k$ 的转移矩阵，然后跑矩阵快速幂优化 DP 即可。

最终答案是 $\sum dp_{n,j,2}$。

时间复杂度 $O(V|S|+|S|^3 \operatorname{log} n)$，$V$ 为字符集大小。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int MOD=998244353;
void upd(int &x,int y){x=(x+y)%MOD;}
int gid(int x,int y){return x*3+y+1;}
int n,len,nxt[35];
char s[35];
struct matrix{
    int a[105][105],n,m;
    void init(int l){
        n=m=l;
        for(int i=1;i<=n;i++){
            for(int j=1;j<=m;j++){
                if(i==j) a[i][j]=1;
                else a[i][j]=0;
            }
        }
    }
    void genz(){
        n=m=3*len;
        for(int i=0;i<len;i++){
            for(int j=0;j<=2;j++){
                for(char c='a';c<='z';c++){
                    int tmp=i;
                    while(tmp&&c!=s[tmp+1]) tmp=nxt[tmp];
                    if(c==s[tmp+1]) tmp++;
                    if(tmp==len&&j<2) a[gid(i,j)][gid(nxt[len],j+1)]++;
                    else if(tmp<len) a[gid(i,j)][gid(tmp,j)]++;
                }
            }
        }
    }
    matrix operator*(const matrix &x)const{
        matrix res;
        res.n=n,res.m=x.m;
        for(int i=1;i<=res.n;i++){
            for(int j=1;j<=res.m;j++){
                res.a[i][j]=0;
                for(int k=1;k<=m;k++){
                    upd(res.a[i][j],a[i][k]*x.a[k][j]%MOD);
                }
            }
        }
        return res;
    }
};
matrix qpow(matrix a,int b){
    matrix res;
    res.init(a.n);
    while(b){
        if(b&1) res=res*a;
        a=a*a,b>>=1;
    }
    return res;
}
signed main(){
    cin>>(s+1)>>n;
    len=strlen(s+1);
    nxt[1]=0;
    for(int i=2,j=0;i<=len;i++){
        while(j&&s[i]!=s[j+1]) j=nxt[j];
        if(s[i]==s[j+1]) j++;
        nxt[i]=j;
    }
    matrix st;
    st.n=1,st.m=3*len,st.a[1][1]=1;
    matrix z; z.genz();
    st=st*qpow(z,n);
    int ans=0;
    for(int i=0;i<len;i++){
        upd(ans,st.a[1][gid(i,2)]);
    }
    cout<<ans;
    return 0;
}
```
