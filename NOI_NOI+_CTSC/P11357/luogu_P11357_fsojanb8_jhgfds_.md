给每个元素一个编号表示最终在第几行。

如果我们可以通过 $2n-1$ 次操作使第 $i$ 行都是 $i$，用 $n$ 次操作对每一行排序就可以了。

如果我们可以通过 $n-1$ 次操作使每一列都是排列，用 $n$ 次操作对每一列排列就通过 $2n-1$ 次操作使第 $i$ 行都是 $i$ 了。

想到这个题

- [P9070 [CTS2023] 琪露诺的符卡交换](https://www.luogu.com.cn/problem/P9070)

由此题结论知可以通过对每一行的重排使每列都是排列。

由于只关心相对顺序（在不在同一列），所以可以固定最后一行，只重排前 $n-1$ 行，只需要 $n-1$ 次操作。

找排列可以通过枚举、状压 dp 等方式实现，因为 $n\le9$。

复杂度：$O(n^2n!)$ 或 $n^22^n$。

```cpp
#include<bits/stdc++.h>
#define low(x) ((x)&(-x))
#define int long long
#define db long double
#define fls fflush(stdout)
using namespace std;
constexpr long long inf=1e18;
inline void read(int &x){
    x=0;char c=getchar();bool neg=0;
    for(;!isdigit(c);c=getchar())neg=(c=='-');
    for(;isdigit(c);c=getchar())x=(x<<1)+(x<<3)+(c^48);
    if(neg)x=-x;
}
inline void read(string &x){
    x="";char c=getchar();
    for(;isspace(c);c=getchar());
    for(;!isspace(c)&&c!=EOF;c=getchar())x+=c;
}
inline void read(char &x){
    x=getchar();
    while(isspace(x))x=getchar();
}
template<typename... T>
inline void read(T&... x){
    (read(x),...);
}
template<typename T>
inline void chmx(T &x,T const &y){
    (x<y)?x=y:T();
}
template<typename T>
inline void chmn(T &x,T const &y){
    (x>y)?x=y:T();
}
// void slvA(){}
// void slvB(){}
int n;
tuple<int,int,int> pre[512];
pair<vector<int>,vector<vector<int>>>get_perm(vector<vector<int>>a){
    int m=a[0].size();
    memset(pre,0,sizeof pre);
    get<1>(pre[0])=1;
    for(int i=1;i<=n;i++){
        for(int S=0;S<(1<<n);S++){
            if(__builtin_popcount(S)!=i)continue;
            for(int j=0;j<m;j++){
                if(S>>a[i-1][j]/n&1^1)continue;
                int T=S^(1<<a[i-1][j]/n);
                if(get<1>(pre[T]))pre[S]={T,j+1,a[i-1][j]};
            }
        }
    }
    vector<int>res;
    int p=(1<<n)-1;
    while(p){
        auto[lst,pos,v]=pre[p];
        res.push_back(v);
        a[__builtin_popcount(p)-1].erase(a[__builtin_popcount(p)-1].begin()+pos-1);
        p=lst;
    }
    ranges::reverse(res);
    return{res,a};
}
void slv(){
    read(n);
    vector<vector<int>>f(n,vector<int>(n));
    for(int i=0;i<n;i++)for(int j=0;j<n;j++)read(f[i][j]);
    vector<vector<int>>perm(n);
    auto g=f;
    for(int c=0;c<n;c++){
        tie(perm[c],g)=get_perm(g);
    }
    for(int c=0;c<n;c++){
        for(int i=c;i<n;i++){
            if(perm[i][n-1]==f[n-1][c]){
                perm[i].swap(perm[c]);
                break;
            }
        }
    }
    cout<<n+n+n-1<<endl;
    for(int i=0;i<n-1;i++){
        cout<<"D ";
        for(int j=0;j<n;j++)cout<<perm[j][i]<<" ";cout<<endl;
    }
    for(int i=0;i<n;i++){
        ranges::sort(perm[i]);
        cout<<"R ";
        for(int x:perm[i])cout<<x<<" ";cout<<endl;
    }
    for(int i=0;i<n;i++){
        vector<int>v;
        for(int j=0;j<n;j++)v.push_back(perm[j][i]);
        ranges::sort(v);
        cout<<"D ";
        for(int x:v)cout<<x<<" ";cout<<endl;
    }
}
signed main(){
    // string s;int t;read(s,t);while(t--)
    // int t,c;read(c,t);while(t--)
    // int t,c;read(t,c);while(t--)
    // int t;read(t);while(t--) 
    slv();
    // if(c==1)slvA();
    // if(s=="first")slvA();
    // else slvB();
    
    return 0;
}
```
