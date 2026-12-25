对于单个子串求解，考虑将 `G` 两两匹配为 $(p_i,p_{m-i+1})$。每步可以使中点移动 $\frac{1}{2}$，总答案为 $\sum|(p_i+p_{m-i+1})-(l+r)|$。$2\nmid m$ 时中间一项只有一半，这是简单的。

从中心向外拓展，此时 $k_i=p_i+p_{m-i+1}$ 是确定的，枚举对应 $l,r$ 求答案。操作形如增加 $k_i$ 或查询 $\sum|k_i-x|$，使用 BIT 可以得到 $O(n^2\log n)$ 做法。

注意到整个过程中询问 $x$ 的移动量是 $O(n^2)$，因此直接用莫队移动指针的方式做就是 $O(n^2)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
using namespace std;
namespace ax_by_c{
typedef long long ll;
constexpr int N=7505;
inline int frstring(char *s){int n=0;char c=getchar();while(c!='G'&&c!='H')c=getchar();while(c=='G'||c=='H')s[++n]=c,c=getchar();return n;}
void wrll(ll x){if(x<0)return (void)(putchar('-'),wrll(-x));if(x>9)wrll(x/10);putchar(x%10+48);}
int n;char s[N];ll ans;
vector<int>pos;int cnt[N][2];
int cc[N*2],pp,lc,rc;ll ws;
inline void move(int t){while(pp<t)pp++,ws+=lc-rc,lc+=cc[pp],rc-=cc[pp];while(t<pp)lc-=cc[pp],rc+=cc[pp],ws-=lc-rc,pp--;}
inline void add(int t,int z){cc[t]+=z,ws+=abs(pp-t)*z,(t<=pp)?(lc+=z):(rc+=z);}
inline ll Q(int t){move(t);return ws;}
void main(){
    n=frstring(s);rep(i,1,n)if(s[i]=='G')pos.pb(i);rep(i,1,n)rep(j,0,1)cnt[i][j]=cnt[i-1][j]+((s[i]=='G')==j);
    rep(sl,0,(int)pos.size()-1)rep(sr,sl,sl+1){
        for(int l=sl,r=sr;0<=l&&r<(int)pos.size();l--,r++){
            add(pos[l]+pos[r],1);
            rep(p,l?(pos[l-1]+1):(1),pos[l])rep(q,pos[r],(r!=(int)pos.size()-1)?(pos[r+1]-1):(n)){
                if(((cnt[q][0]-cnt[p-1][0])&1)&&((cnt[q][1]-cnt[p-1][1])&1))ans--;
                else{if((cnt[q][1]-cnt[p-1][1])&1)ans-=abs((p+q)-pos[l+((r-l)>>1)]*2)/2;ans+=Q(p+q);}
            }
        }
        for(int l=sl,r=sr;0<=l&&r<(int)pos.size();l--,r++)add(pos[l]+pos[r],-1);
    }
    wrll(ans),putchar('\n');
}
}
int main(){
    auto _Tst=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
    return 0;
}
/*
ulimit -s 262144
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
