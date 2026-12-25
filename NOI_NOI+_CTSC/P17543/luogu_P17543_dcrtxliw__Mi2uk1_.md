我们先考虑对于一个固定的序列如何计算最大贡献。运用经典 trick 把左括号看成 $1$，右括号看成 $-1$，设 $dp(i,j)$ 表示考虑了序列前 $i$ 个位置，前缀和为 $j$ 的最大贡献，有 $dp(i,j)=\max(dp(i-1,j+1),dp(i-1,j-1)+w_i)$，当 $dp(i-1,j+1)-dp(i-1,j-1)\geq w_i$ 时从 $dp(i-1,j+1)$ 转移。

由于奇数 $i$ 处只有奇数 $j$ 合法，偶数同理，所以维护 $f(i,k)$ 表示 $i$ 处第 $k$ 个合法的 $dp(i,j)$ 的值，维护差分 $d_j=f(i,j+1)-f(i,j)$，由上文的结论知 $d_j\geq w_i$ 时会从 $f(i-1,j+1)$ 转移过来。不难发现此时 $f(i,j)$ 关于 $j$ 是凸的。所以做类似 slope trick 的操作，维护一个大根堆，每次加入 $w_i$，当最小的 $j$ 不合法时（奇数 $i$ 处转移到 $j$ 为 $-1$）弹出最大值并累加答案即可计算。

规范一下这个做法，即去首尾后每次向堆中加入两个数并弹出当前最大值累加贡献，最后额外加上第一个位置的贡献即为答案。这个做法直接套到此题上只能做 $t_i=3$。我们考虑把这个 slope trick 重写成贪心的形式：第一个位置必须填左括号，最后一个位置必须填右括号，中间每次加入位置并贪心地决策一个最大位置填写左括号。

同样地，我们可以反过来决策右括号，维护一个小根堆计算右括号位置的最小贡献。于是我们可以把每次弹出的数丢入另一个堆中供后续决策，这就完成了反悔的操作。具体地，$t_i=1$ 时，把小根堆决定填右括号的位置累加贡献后丢入大根堆中，代表这个位置将来还可以变成左括号。于是这样做我们就可以支持 $t_i=1,t_i=3$。

$t_i=2$ 时两头加入会打乱整个序列的奇偶性，这是难以维护的。发现我们在一开始先去掉了首尾，如果这个时候能让首尾和这一个操作一起加入，就不会破坏奇偶性了。

据此启发，一个很厉害的操作是我们可以同时维护当前序列去头去尾之后的信息，当 $t_i=2$ 时就可以把序列头尾和当前修改同时加入这个信息中，并让此信息为当前序列的信息，原序列的信息作为当前序列去头去尾的信息即可。总复杂度 $O(Q\log Q)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define i28 __int128
#define ull unsigned long long
#define pii pair<int,int>
#define pll pair<long long,long long>
#define fir first
#define INF (1e15)
#define sec second
#define pb push_back
#define eb emplace_back

const int N=1e5+9,M=4e5+9;
const int base=251,MOD=998244353;
const double eps=1e-9;
inline void chkmax(int &x,int y){x=x<y?y:x;}
inline void chkmin(int &x,int y){x=x<y?x:y;}
inline void chkmax(ll &x,ll y){x=x<y?y:x;}
inline void chkmin(ll &x,ll y){x=x<y?x:y;}
inline int lowbit(int x){return x&(-x);}
int qpow(int a,int b,int p){
    int ret=1;
    while(b){
        if(b&1) ret=1ll*ret*a%p;
        a=1ll*a*a%p;
        b>>=1;
    }
    return ret;
}

struct info{
    ll ans,L,R; bool emp;
    priority_queue<ll> q1;
    priority_queue<ll,vector<ll>,greater<ll> > q2;
    info(){emp=1; ans=0;}
    void pfront(ll x,ll y){
        if(emp){
            L=x,R=y; ans=x; emp=0;
            return ;
        }
        q2.push(L); q2.push(y); L=x;
        ans+=(x+y-q2.top());
        q1.push(q2.top()); q2.pop();
    }
    void pback(ll x,ll y){
        if(emp){
            L=x,R=y; ans=x; emp=0;
            return ;
        }
        q1.push(R); q1.push(x); R=y;
        ans+=q1.top();
        q2.push(q1.top()); q1.pop();
    }
};
void Mian(int TestCase){
    int Q; cin>>Q;
    info s1,s2;
    for(int i=1;i<=Q;++i){
        int op,x,y; cin>>op>>x>>y;
        if(i==1){
            if(op==1) s1.pfront(y,x);
            if(op>=2) s1.pback(x,y);
            cout<<s1.ans<<'\n';
            continue;
        }
        int L=s1.L,R=s1.R;
        if(op==1){
            s1.pfront(y,x);
            s2.pfront(x,L);
        }
        if(op==2){
            s2.pfront(x,L); s2.pback(R,y);
            swap(s1,s2);
        }
        if(op==3){
            s1.pback(x,y);
            s2.pback(R,x);
        }
        cout<<s1.ans<<'\n';
    }
}
void Mianclr(){

}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);

	//freopen("brackets.in","r",stdin);
	//freopen("brackets.out","w",stdout);

    int c=0,T=1; cin>>T;
    while(T--){
		Mian(c);
		Mianclr();
	}
}

```
