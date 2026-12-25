考虑愚蠢序列的必要条件。

- $\sum\limits_{i=1}^np'_i=n$

- 一个大于 $1$ 的数只与 $0$ 相邻。

- $1$ 只有在不被操作的情况下才能和其他 $1$ 相邻，这就是说如果存在 $i\in\{1,2,3,\cdots,n-1\},p'_i=p'_{i+1}=1$，有 $\sum\limits_{j=1}^ip'_j=i$。

不难看出满足这些条件的序列都是愚蠢序列。

设 $f_{i,j,k}$ 表示前 $i$ 个位置的和是 $j$，第 $i$ 个位置填的是 $k$ 的权值和。转移：

$$f_{i-1,j,k}\to f_{i,j,0}$$

$$x_i^vf_{i-1,j-v,0}\to f_{i,j,v}(v>0)$$

$$x_if_{i-1,i-1,1}\to f_{i,i,1}$$

可以得到 45 分。

注意到我们不关心最后一个数是啥，只关心是不是 $0,1$。于是可以改成 $f_{i,j,0/1/2}$ 表示前 $i$ 个位置的和是 $j$，第 $i$ 个位置填的是 $k=0,k=1,k\ge 2$ 的权值和。转移：

$$f_{i-1,j,k}\to f_{i,j,0}$$

$$x_i^vf_{i-1,j-v,0}\to f_{i,j,\min(v,2)}(v>0)$$

$$x_if_{i-1,i-1,1}\to f_{i,i,1}$$

现在只需要优化第二种转移。

注意到当 $j$ 增加时 $s$ 变化的只有转移系数翻了 $x_i$ 倍，新增了 $x_i^2f_{i-1,j-1,0}$，因此只需要保留上一次的 $s=\sum\limits_{v=2}^jx_i^vf_{i-1,j-v,0}$ 即可。转移：

$$f_{i-1,j,k}\to f_{i,j,0}$$

$$x_if_{i-1,j-1,0}\to f_{i,j,1}$$

$$s\to f_{i,j,2}$$

$$x_if_{i-1,i-1,1}\to f_{i,i,1}$$

当 $j\gets j+1$ 时 
$$s\gets x_i(s+x_if_{i-1,j-1,0})$$

可以得到满分。

code：

```cpp
#include<bits/stdc++.h>
#define low(x) ((x)&(-x))
#define int long long
#define db long double
#define y0 jp8akioi
#define y1 jbhakioi
#define yn baka24akioi
#define fls fflush(stdout)
using namespace std;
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
    (x<y)?x=y:0ll;
}
template<typename T>
inline void chmn(T &x,T const &y){
    (x>y)?x=y:T();
}
constexpr int mod=1e9+7;
int n,x[8005],f[2][8005][3];
void slv(){
    read(n);
    for(int i=1;i<=n;i++)read(x[i]);
    f[0][0][0]=1;
    for(int i=1;i<=n;i++){
        memset(f[i&1],0,sizeof f[i&1]);
        int s=0;
        for(int j=0;j<=n;j++){
            for(int k=0;k<=2;k++)(f[i&1][j][0]+=f[i&1^1][j][k])%=mod;
            if(j>=1)(f[i&1][j][1]+=f[i&1^1][j-1][0]*x[i])%=mod;
            if(j>=2){
                (s+=f[i&1^1][j-2][0]*x[i])%=mod;
                (s*=x[i])%=mod;
                (f[i&1][j][2]+=s)%=mod;
            }
            if(i==j)(f[i&1][j][1]+=f[i&1^1][j-1][1]*x[i])%=mod;
        }
    }
    int ans=0;
    for(int i=0;i<=2;i++)(ans+=f[n&1][n][i])%=mod;
    cout<<ans<<endl;
}   
signed main(){
    slv();
    return 0;
}
```
