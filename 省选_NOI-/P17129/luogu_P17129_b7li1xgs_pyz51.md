首先，修改一个点的值相当于删去这个点，理由如下。

$$
\begin{aligned}
(x \oplus y)+(x \oplus k)&=(x \oplus y)\oplus(x \oplus k)+2((x \oplus y) \& (x \oplus k))\\
&\ge (x \oplus y)\oplus(x \oplus k)\\&=y\oplus k
\end{aligned}
$$

所以被修改的数和左边或者右边相等是最优的，这个时候这 $3$ 个数异或值的贡献就是左右两边的异或，相当于把这个数删去了。

为了让 $1$ 和 $n+1$ 满足以上性质，我们给 $a_0$ 和 $a_{n+1}$ 设成 $0$。

很容易得到朴素的 dp。令 $dp_i$ 表示考虑到 $a_i$ 且不删除 $a_i$ 的最小代价。考虑枚举上一个不删的位置，可以得到以下转移公式：

$$
dp_i=\min\limits_{j=0}^{i-1} (dp_j+(i-j-1)\cdot C+(a_i\oplus a_j))
$$

$dp_{n+1}$ 就是答案。

这个题在模考的时候有一个特殊性质 $a_i < 2^9$。考虑对 $a_i$ 开桶，桶里存 $\min (a_j-j\cdot C)$，每次从对应的桶里取数就行了。

那么由于 $2^9\times 2^9=2^{18}$，就能更自然的想到正解。  
将 $a_i$ 在二进制下的前 $9$ 位和后 $9$ 位分开讨论。  

记 $g_{x,y}$ 表示前 $9$ 位为 $x$ 的数中对后 $9$ 位为 $y$ 的数能产生的最小贡献。

为了方便表述，记 $x$ 的前 $9$ 位为 $l_x$，后 $9$ 位为 $r_x$。

查询的时候遍历所有可能的前 $9$ 位（$x$），那么转移可以写为：

$$
dp_i=\min\limits_{x=0}^{2^9-1}(g_{x,r_{a_i}}+(i-1)\cdot C+2^9(x\oplus l_{a_i}))
$$

修改时遍历所有可能的后 $9$ 位（$g_{l_{a_i},x}$），记录 $a_i$ 的贡献 $dp_i-i\cdot C$。

这样就能做到 $O(n\sqrt{V})$ 的时间复杂度。

# AC Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
const int M=2e5+5;
const int inf=2147483647;
const long long lof=9223372036854775807;
#define int long long
#define bug cout<<"...here..."<<endl;
#define mem(a,b) memset(a,b,sizeof a)
#define CLOSE ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
#define F first
#define S second
#define lowbit(x) (x&-x)
inline int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return x*f;
}
int Stack[105];
inline void print(int x){
    int cnt=0;
    if(x<0) putchar('-'),x=-x;
    while(x){
        Stack[++cnt]=x%10;
        x/=10;
    }
    while(cnt--) putchar((char)Stack[cnt+1]+'0');
    return;
}
int n,a[N],c[N],dp[N],sum[N],t1[1000],t2[1000],C;
int g[512][512];
signed main(){
    CLOSE
    int T;
    cin>>T;
    while(T--){
        cin>>n>>C;
        a[n+1]=0;
        for(int i=1;i<=n;i++) cin>>a[i];
        for(int i=1;i<=n;i++) c[i]=C,sum[i]=sum[i-1]+c[i];
        mem(g,0x3f);
        dp[0]=0;
        int j=0, L=0;
        int v=0;
        for(int l=0;l<512;l++) g[j][l]=min(g[j][l],v+(l^L));
        for(int i=1;i<=n+1;i++){
            int le=a[i]>>9,ri=a[i]&511;//拆出前后9位
            int minn=lof;
            for(int j=0;j<512;j++){
                if(g[j][ri]>=lof) continue;
                int tmp=g[j][ri]+((j^le)<<9);
                if(tmp<minn) minn=tmp;//寻找最小贡献
            }
            dp[i]=minn+sum[i-1];
            int j=a[i]>>9,p=a[i]&511;
            int v=dp[i]-sum[i];//转移
            if(i==n+1) v=dp[i]-sum[n];
            for(int l=0;l<512;l++) g[j][l]=min(g[j][l],v+(l^p));//统计a[i]的贡献
        }
        cout<<dp[n+1]<<'\n';
    }
    return 0;
}
```
