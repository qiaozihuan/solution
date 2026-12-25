[P8968 觅光 | Searching for Hope (hard ver.)](https://www.luogu.com.cn/problem/P8968)

---

[这是 easy ver. 题解](https://www.luogu.com.cn/article/qvhweqwr)

我们要优化答案计算的过程，回顾这个式子：$ans \leftarrow ans+\min(ans,sum_{bro_i})$。会发现 $ans$ 最多翻倍 $\log$ 次，以此为突破点：定义 $f_{i,j}$ 为点 $i$ 到根的路径上最深的满足兄弟结点子树和大于等于 $2^j$ 的结点，预处理是简单的。则每次从点 $i$ 跳到 $f_{i,\lceil\log ans\rceil}$，在这个点后到点 $i$ 的路径上一定都只需要将兄弟结点子树和相加，这个可以预处理。而这个点的贡献单独判断。

时间复杂度 $O(n\log \sum c_i)$。注意这样的做法常数大。

---

::::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define FOR(i,a,b) for(int i=(a),E##i=(b);i<=E##i;i++)
#define REV(i,a,b) for(int i=(a),E##i=(b);i>=E##i;i--)
#define CLOSE_TIE ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define psbk push_back
#define endl '\n'
template <typename T>
void _outval(string s,int p,const T &t) {cout<<s.substr(p,s.length()-p)<<'='<<t<<endl; }
template <typename T, typename... Args>
void _outval(string s,int p,const T &t,const Args &...rest){
    string n="";
    while(s[p]!=',') n+=s[p++];
    cout<<n<<'='<<t<<", ";
    _outval(s,p+1,rest...);
}
#define outval(...) _outval(#__VA_ARGS__,0,__VA_ARGS__)
#define outarr(a,be,ed)\
{cout<<(#a)<<": ";\
FOR(iiii,be,ed)cout<<'['<<iiii<<"]="<<a[iiii]<<(iiii<ed?", ":"\n");}
const int N=1e6+5;
int n,fa[N],bro[N],son[2][N],f[65][N];
bool typ[N];
ll sum[N],psum[N],C;
ll read(){
    char c=getchar_unlocked();
    ll f=1,res=0;
    while(c<'0'||c>'9'){
        if(c=='-') f=-1;
        c=getchar_unlocked();
    }
    while(c>='0'&&c<='9'){
        res=res*10+c-'0';
        c=getchar_unlocked();
    }
    res*=f;
    return res;
}
void write(ll x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
int main(){
    n=read();
    FOR(i,2,n){
        fa[i]=read();
        son[typ[i]=son[0][fa[i]]][fa[i]]=i;
    }
    FOR(i,1,n) bro[i]=son[!typ[i]][fa[i]];
    FOR(i,1,n){sum[i]=read(); C+=sum[i];}
    REV(i,n,1) sum[i]+=sum[son[0][i]]+sum[son[1][i]];
    FOR(i,0,__lg(C))
        FOR(j,1,n)
            f[i][j]=(sum[bro[j]]>=(1ll<<i)?j:f[i][fa[j]]);
    FOR(i,1,n) psum[i]=psum[fa[i]]+sum[bro[i]];
    FOR(i,1,n){
        ll ans=sum[i];
        int now;
        for(now=i;now;now=fa[now]){
            if(sum[bro[now]]>ans) ans<<=1;
            else{
                int t=f[__lg(ans)][now]; ans+=psum[now]-psum[t]; now=t;
                if(sum[bro[now]]<ans) ans+=sum[bro[now]];
                else ans<<=1;
            }
        }
        write(ans),putchar(' ');
    }
    return 0;
}
```
::::
