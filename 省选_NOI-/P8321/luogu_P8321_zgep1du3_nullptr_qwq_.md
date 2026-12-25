妙妙题。

这两个东西很割裂，又和权值相关。$A,B$ 两个序列扔在一起后从大到小排序。设组成的序列是长 $2n$ 的序列 $C$，我们对每个点染色，如果来自于 $A$ 染色为黑，反之为白。考虑 $f(\pi)=\prod_{i=1}^n\min(A_i,B_{\pi(i)})$ 转化为 $n$ 对黑白的配对，一个方案的权值就是这些 $\min$ 相乘。求所有配对方案的总和。

因为这个序列已经有序。贡献的那个数就是靠后的数。这种问题容易想到用 dp 求解。不难想到令 $f[i][j]$ 表示 $c$ 的前 $i$ 个数，配对 $j$ 个的权值总和。转移时考虑 $c[i]$ 是否作为某一对靠后的那个即可。

初始情况：$f[i][0]=1$，答案：$f[2n][n]$。

转移时枚举 $i,j$，有：

$$f[i][j]=f[i-1][j-1]\times c[i]\times (pre_i-j+1)+f[i-1][j]$$

其中 $pre_i$ 表示 $[1,i]$ 中有多少与 $c[i]$ 异色的位置，$pre_i-j+1$ 的含义就是考虑 $c[i]$ 可以与哪些前面的去配对，贡献算 $c[i]$ 的。

总时间复杂度 $O(n^2)$。有点卡空间。

```cpp
struct node{
    int x,fl;
    bool operator<(const node &a)const{
        return x>a.x;
    }
}a[maxn*2];
int f[maxn*2][maxn],g[maxn*2][2];
signed main(){
    int n=read();
    F(i,1,n<<1){
        a[i].x=read();
        a[i].fl=(i<=n);
    }
    sort(a+1,a+2*n+1);
    F(i,1,n<<1){
        g[i][0]=g[i-1][0]+(a[i].fl==0);
        g[i][1]=g[i-1][1]+(a[i].fl==1);
    }
    F(i,1,n<<1){
        int tmp=g[i][a[i].fl^1];
        f[i][0]=1;
        F(j,1,min(i>>1,n)){
            if(tmp>=j) f[i][j]=(1ll*(1ll*f[i-1][j-1]*a[i].x%mod)%mod*(tmp-j+1))%mod;
            add(f[i][j],f[i-1][j]);
        }
    }
    ll ans=f[n*2][n];
    F(i,1,n) mul(ans,qpow(i,mod-2));
    printf("%lld",ans);
}
```
