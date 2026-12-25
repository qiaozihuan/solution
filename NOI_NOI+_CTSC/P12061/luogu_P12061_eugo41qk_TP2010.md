首先假设我们有 $l$ 把锁，$l+k$ 把钥匙。

第一个人没有任何线索，随机选锁和钥匙，打开的概率是 $\frac{1}{l+k}$。如果成功了 $l$ 直接减少 $1$。

然后假设第一个人没有打开，再来看第二个人会用什么策略。

假设第一个人用了锁 $L_1$，钥匙 $K_1$ 第二个人已知了 $L_1$ 不匹配 $K_1$，而其他的锁和钥匙都没有信息，所以第二个人一定会选择 $L_1$ 或 $K_1$ 去试。

- 假设选择 $L_1$ 去试，则由于排除了一把钥匙，所以概率为 $\frac{1}{l+k-1}$。

- 假设选择 $K_1$ 去试，此时有两种情况：

  - 若 $K_1$ 是假钥匙，则肯定打不开，概率为 $0$。

  - 若 $K_1$ 是真钥匙，考虑先算一下真钥匙的概率是多少：已知条件 $A$（$K_1$ 不能打开 $L_1$），求事件 $B$（$K_1$ 真钥匙）的概率，有

  - $P(B|A)=\frac{P(B)P(A|B)}{P(A)}=\frac{\frac{l}{l+k}\frac{l-1}{l}}{\frac{l+k-1}{l+k}}=\frac{l-1}{l+k-1}$

  - 再求事件 $C$（第二个人用 $K_1$ 打开了锁），$P(C|A)=P(C|B)P(B|A)=\frac{1}{l-1}\frac{l-1}{l+k-1}=\frac{1}{l+k-1}$。

两种情况的概率是相同的，但是方案数其实是不同的。

我们用 $K_1$ 配对成功可能是和 $l-1$ 把锁中的一把，这个 $\frac{1}{l+k-1}$ 是有 $l-1$ 种方案，$L_1$ 配对成功可能是和 $l+k-1$ 中的某一把钥匙，有 $l+k-1$ 种方案。

这 $2l+k-2$ 种方案的概率是相同的，但方案数不同，所以我们选 $L_1$ 和 $K_1$ 去试的概率不同的。

故我们有 $\frac{l-1}{2l+k-2}$ 的概率选 $K_1$，有 $\frac{l+k-1}{2l+k-2}$ 的概率选 $L_1$。

---

然后如果第二个人试成功了，则 $l$ 减 $1$。

假设第二个人失败了，考虑第三个人。

此时会出现第二个人新试过的 $K_2$ 或 $L_2$，但是肯定信息是集中在 $L_1$ 和 $K_1$ 上的。所以我们还是选择用 $L_1,K_1$ 去试，且重复上一个人的选择。

如果用锁去试概率为 $\frac{1}{l+k-2}$，如果用钥匙去试概率也为 $\frac{1}{l+k-2}$。

于是之后每个人都会和上一个人用同样的选择，且去除错误选项。如果某个人试成功了直接把 $l$ 减 $1$。

当然，如果一把钥匙连续配对了 $l$ 次都没有对，说明是假钥匙，把 $k$ 减 $1$。

对于锁来说，如果一把锁最多连续配对 $l+k$ 次，最后一次一定成功。

于是我们如果要转移就只需要在配对成功的时候转移，$l$ 和 $k$ 在试了一定次数后一定会减少，所以不会出现循环转移的情况。同时，如果试成功后，之前的信息就没用了，因为一直都是和目前的钥匙或锁尝试配对，现在成功后它退出了，所以对后面的局面没有影响。

---

记 $f_{l,k,i}$ 表示有 $l$ 把锁，$k$ 把假钥匙，第 $i$ 个人作为后面试锁或钥匙的第一人的操作的概率。

初始状态为：$f_{L,K,0}=0$，这里我们把人的编号从 $0$ 开始，这样方便取模操作。

考虑 $f_{l,k,i}$ 的转移：

- 假设一直试一把锁。

  - 下一个状态有 $l-1$ 把锁，假钥匙数量不变。

  - 至于下一次是在哪个人成功的，我们是知道最多试 $l+k$ 次的，假设试了 $j$ 次，第一次成功的概率为 $\frac{1}{l+k}$，第二次为 $(1-\frac{1}{l+k})\frac{1}{l+k-1}=\frac{1}{1+k}$。故容易发现连续试 $1\sim l+k$ 次，每一种都是 $\frac{1}{l+k}$ 的概率。

  - 最后记得乘上选择试锁的概率。

  - $\frac{l+k-1}{2l+k-2}\frac{1}{l+k}f_{l,k,i}\to f_{l-1,k,(i+j)\bmod n} \ \ (1\le j\le l+k)$

- 假设一直试钥匙。

  - 如果是假钥匙，则要试 $l$ 次。

  - $\frac{l-1}{2l+k-2}\frac{k}{l+k}f_{l,k,i}\to f_{l,k-1,(i+l)\bmod n}$

  - 如果是真钥匙，最多试 $l$ 次，同样可以分析出来成功概率都为 $\frac{1}{l}$。

  - $\frac{l-1}{2l+k-2}\frac{l}{l+k}\frac{1}{l}f_{l,k,i}\to f_{l,k-1,(i+j)\bmod n} \ \ (1\le j\le l)$

至于统计答案，我们容易知道如果是试锁或真钥匙，转移到了第 $i$ 个人，则成功次数是贡献到了第 $i-1$ 个人，直接加上即可。

直接转移复杂度 $O((L+K)NLK)$。

注意到试锁或真钥匙的转移是连续转移，且贡献与 $j$ 无关，直接差分改为单点加。

时间复杂度 $O(NLK)$。

**corner case**: 注意到在转移的时候，如果 $l=1,k=0$，此时下一个人直接白嫖一次，但是上面的转移系数都为 $0$，无法贡献。问题出在我们以至少有一把锁 $L_1$，
一把钥匙 $K_1$ 被试过且失败为前提，所以单次方案数为 $2l+k-2$，但是这种情况下是没有锁有已知信息，但是可以直接得到结论。特判掉即可。

:::info[Code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define LG(x) (31^__builtin_clz(x))
#define ll long long 
const int N=55,M=5005,mod=1e9+7;
namespace Fastio{
    #define SIZIO (1<<22)
    #define gc() (rp1==rp2&&(rp2=(rp1=buf)+fread(buf,1,SIZIO,stdin))==rp1?EOF:*rp1++)
    char buf[SIZIO+1],*rp1,*rp2;
    inline int read(){
        int d=0,f=0;char ch=gc();
        while (!isdigit(ch)) f|=(ch=='-'),ch=gc();
        while (isdigit(ch)) d=(d<<1)+(d<<3)+ch-'0',ch=gc();
        return f?-d:d;
    }
};using namespace Fastio;

inline void add(int &x,int y) {x+=y;(x>=mod)&&(x-=mod);}

int n,K,L,inv[M*3],f[M][N][N];
inline int m(int x) {(x>=n)&&(x%=n);return x;}
inline void init(int n){
    inv[0]=inv[1]=1;
    for (int i=2;i<=n;i++) inv[i]=1ull*(mod-mod/i)*inv[mod%i]%mod;
}

int ans[N];

inline void solve(int f[],int i,int d,int val){
    //给 f 的 i+1~i+d(mod n) 加上 val
    int C=d-(n-1-i),D=C/n;
    if (C<=0){add(f[i+1],val);add(f[i+d+1],mod-val);return ;}
    add(f[i+1],val),C%=n,add(f[0],1ull*D*val%mod);
    if (C>0) add(f[0],val),add(f[C],mod-val);
}

signed main(){
    n=read(),L=read(),K=read();
    init(K+L<<1);
    f[L][K][0]=1,f[L][K][1]=mod-1;
    for (int l=L;l>=0;l--)
        for (int k=K;k>=0;k--){
            for (int i=0,val;i<n;i++){
                if (i) add(f[l][k][i],f[l][k][i-1]);//把差分数组还原
                if (k==0&&l==1)//特判，把贡献加上
                    add(ans[i],f[l][k][i]),add(ans[i+1],mod-f[l][k][i]);

                if (!l||!f[l][k][i]) continue;
                int INV=1ull*inv[l+k]*inv[2*l+k-2]%mod;//系数的分母

                //假钥匙
                if (k){
                    val=1ull*f[l][k][i]*INV%mod*(l-1)%mod*k%mod;
                    add(f[l][k-1][m(i+l)],val);
                    add(f[l][k-1][m(i+l)+1],mod-val);
                }
                
                //锁
                val=1ull*f[l][k][i]*INV%mod*(l+k-1)%mod;
                solve(f[l-1][k],i,l+k,val);
                solve(ans,(i+n-1)%n,l+k,val);
                //注意是贡献到了上一个人，所以是 i-1(mod n)

                //真钥匙
                val=1ull*f[l][k][i]*INV%mod*(l-1)%mod;
                solve(f[l-1][k],i,l,val);
                solve(ans,(i+n-1)%n,l,val);
            }
        }
    for (int i=1;i<n;i++) add(ans[i],ans[i-1]);//ans 也是采用了差分
    for (int i=0;i<n;i++) printf("%d ",ans[i]);puts("");
    return 0;
}
```

:::

---

偷偷问一句，这题提交后每个点的时间怎么这么小？是真实的吗？
