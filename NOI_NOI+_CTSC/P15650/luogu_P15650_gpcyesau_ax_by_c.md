考虑从前往后直接 dp。

由于需要处理匹配上个 kmp 自动机，然后考察以 border （最长匹配后缀）前面位置为开头的子串的字典序 $<s$ 贡献。

由于它们匹配不上所以贡献形式已经确定了，一定是每次 push_back 时不贡献或必贡献，border 部分贡献可以暴力预处理。

于是设 $f_{i,j,k,0/1}$ 表示当前 border 长度，当前字典序 $<s$ 子串数，当前 border 之前一定贡献的开头个数，以及是否完整匹配过 $s$，时的最小长度。

注意到 $j=\Omega(k^2)=O(m)$，因此 $j=O(\sqrt m)$，时间复杂度 $O(nm\sqrt m)$。

卡空间，把若干 `int` 压成一个，但是目测不如 `bitset`。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
using namespace std;
namespace c0dE1ng{
constexpr int intinf=1e9;
constexpr int N=305;
constexpr int M=2005;
constexpr int B=80;
constexpr int S=N*M*B*2;
inline bool cmp(const int n,const char *a,const int m,const char *b){rep(i,1,min(n,m))if(a[i]!=b[i])return a[i]<b[i];return n<m;}
int n,m,limk;char s[N],ss[N];
int kmp[N],ti[N][2],tj[N][2],tk[N][2];
struct node{int i,j,k,l;};inline node trs(const node u,const int w){
    node v={ti[u.i][w],u.j+tj[u.i][w]+u.k,u.k+tk[u.i][w],u.l};
    return v.l|=v.i==n,v;
}
int bs[4];inline int ID(const node u){return u.i*bs[0]+u.j*bs[1]+u.k*bs[2]+u.l*bs[3];}
inline node DI(const int u){return {u/bs[0],u%bs[0]/bs[1],u%bs[1]/bs[2],u%bs[2]/bs[3]};}
queue<int>que;int dis[S],pre[S];
void slv(){
    cin>>n>>m>>(s+1);
    for(int i=2,j=0;i<=n;i++){while(j&&s[j+1]!=s[i])j=kmp[j];kmp[i]=j+=s[j+1]==s[i];}
    rep(i,0,n)rep(j,0,1){
        int &I=ti[i][j],&J=tj[i][j],&K=tk[i][j];
        copy_n(s+1,i,ss+1),ss[i+1]='0'+j,I=i;while(I&&s[I+1]!='0'+j)I=kmp[I];I+=s[I+1]=='0'+j;
        J=K=0;rep(k,1,i+1){const int t=cmp(i-k+2,ss+k-1,n,s);J+=t,K+=t&&k<=i+1-I;}
    }
    limk=0;for(int sum=0;sum<=m;limk++,sum+=limk);
    bs[3]=1,bs[2]=bs[3]*2,bs[1]=bs[2]*(limk+1),bs[0]=bs[1]*(m+1);
    while(!que.empty())que.pop();
    rep(i,0,(n+1)*(m+1)*(limk+1)*2)dis[i]=intinf;
    dis[0]=0,que.push(0);while(!que.empty()){
        const int idx=que.front();que.pop();const node u=DI(idx);rep(w,0,1){
            const node v=trs(u,w);if(v.j==m&&v.l){
                vector<int>ans={w};for(int t=idx;dis[t];){const int T=pre[t];ans.pb(t==ID(trs(DI(T),1))),t=T;}
                reverse(ans.begin(),ans.end());for(auto w:ans)cout<<w;cout<<'\n';
                return ;
            }if(v.j>m||v.k>limk)continue;
            const int xdi=ID(v);if(dis[xdi]!=intinf)continue;
            dis[xdi]=dis[idx]+1,pre[xdi]=idx,que.push(xdi);
        }
    }
    cout<<"Impossible\n";
}
void main(){
    cin.tie(0)->sync_with_stdio(0);
    int csi,T;cin>>csi>>T;
    while(T--)slv();
}
}
int main(){
    // [[maybe_unused]]auto bot1=freopen("string.in","r",stdin);
    // [[maybe_unused]]auto bot2=freopen("string.out","w",stdout);
    auto _Tbe=TIME;
    c0dE1ng::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tbe<<'\n';
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static string.cpp -o %;size %;./%
*/
```
:::
