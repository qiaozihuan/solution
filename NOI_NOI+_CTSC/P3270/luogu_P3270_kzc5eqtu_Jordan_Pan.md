## 0

[caizi](https://www.luogu.com.cn/user/728853) 生日快乐！愿你新的一岁越来越萌，爪子越来越软，能继续用你的可爱迷倒所有人。什么时候才能看到你的女装呢？

## 1

题目描述比较神秘，每门课有 $a_i$ 个分数（这里因为我的式子问题，规定分数越小实力越强，做法是一样的），要求恰好 $K$ 个人每门课的分数都大于等于 caizi，并且每门课 caizi 的排名都要恰好为 $b_i$，即有 $b_i-1$ 个人的分数比 caizi 小。

**为了方便，我们令 $n\leftarrow n-1$，$b_i\leftarrow b_i-1$。**

看到恰好 $K$ 个人，于是先二项式反演，考虑如果钦定了 caizi 至少碾压了 $k$ 个人要怎么算。

先选出 $k$ 个人，方案数为 $\binom nk$。

然后对于每门课 $i$，选出 $b_i$ 个分比 caizi 低的人，方案数为 $\binom{n-k}{b_i}$。

尝试枚举 caizi 的分数 $j$，那么 $b_i$ 个比 caizi 分低的人可以在 $j-1$ 个低分里随便选，方案数为 $(j-1)^{b_i}$。

剩下的人可以在 $a_i-j+1$ 个高分里随便选（注意是大于等于），方案数为 $(a_i-j+1)^{n-b_i}$。

把上面的东西全部搞到一起起来就是答案了。最后再二项式反演回去即可。

:::info[代码]

```cpp
constexpr int _=105,mod=1e9+7;
void Add(int &x,int y){if((x+=y)>=mod)x-=mod;}
void Mul(int &x,int y){x=1ll*x*y%mod;}
int pw(int x,int y=mod-2){
    for(int v=1;;y>>=1,Mul(x,x)){
        if(!y)return v;
        if(y&1)Mul(v,x);
    }
}
int C[_][_];
void init(int M){
    C[0][0]=1;
    for(int i=1;i<=M;++i){
        C[i][0]=C[i][i]=1;
        for(int j=1;j<i;++j){
            C[i][j]=C[i-1][j];
            Add(C[i][j],C[i-1][j-1]);
        }
    }
}
int n,m,K,a[_],b[_];
int F[_],ans;
int main(){
    rd(n),rd(m),rd(K);init(--n);
    for(int i=1;i<=m;++i)rd(a[i]);
    for(int i=1;i<=m;++i)rd(b[i]);
    for(int k=0;k<=n;++k){
        F[k]=C[n][k];
        for(int i=1;i<=m;++i){
            if(n-k-b[i]+1<0){F[k]=0;break;}
            int val=0;
            for(int j=1;j<=a[i];++j){
                Add(val,1ll*pw(j-1,b[i]-1)*pw(a[i]-j+1,n-b[i]+1)%mod);
            }
            Mul(val,C[n-k][b[i]-1]);
            Mul(F[k],val);
        }
    }
    for(int i=K;i<=n;++i){
        int val=1ll*C[i][K]*F[i]%mod;
        if((i-K)&1)ans=(ans-val+mod)%mod;
        else Add(ans,val);
    }
    printf("%d\n",ans);
}
```

:::

复杂度为 $O(nmV)$，这道题 $a_i$ 的值域达到了 $10^9$，无法通过。caizi 什么时候女装。

## 2

我们再来看一下这个式子：

$$
\sum_{j=1}^{a_i}(j-1)^{b_i}(a_i-j+1)^{n-b_i}
$$

先把这个 $j-1$ 换掉：
$$
=\sum_{j=0}^{a_i-1}j^{b_i}(a_i-j)^{n-b_i}
$$


尝试把后面的 $(a_i-j)^{n-b_i}$ 拆一下：
$$
=\sum_{j=0}^{a_i-1}j^{b_i}\sum_{p=0}^{n-b_i}\binom{n-b_i}p(-1)^{n-b_i-p}a_i^pj^{n-b_i-p}
$$
交换求和顺序：
$$
=\sum_{p=0}^{n-b_i}\binom{n-b_i}p(-1)^{n-b_i-p}a^p\sum_{j=0}^{a_i-1}j^{b_i}j^{n-b_i-p} \\
=\sum_{p=0}^{n-b_i}\binom{n-b_i}p(-1)^{n-b_i-p}a^p\sum_{j=0}^{a_i-1}j^{n-p}
$$
$b_i$ 的范围是小的，可以直接枚举，于是现在要算的就是 $\sum_{j=0}^{a_i-1}j^{n-p}$。

我不会等幂数列求和。查询了一下发现 $S_k(n)=\sum_{i=0}^ni^k$ 是一个关于 $n$ 的 $k+1$ 次多项式。

这里的指数 $n-p$ 也比较小，那可以预处理点值，拉格朗日插值就可以 $O(n^2)$ 求解了。加上取连续整数为横坐标的优化就能单次 $O(n)$ 求解了。

复杂度是 $O(n^3m)$，欸怎么比其它题解都劣啊。好像少预处理了一点东西。不管了，caizi 什么时候女装。

## 3

:::info[代码]
```cpp
constexpr int _=105,mod=1e9+7;
void Add(int &x,int y){if((x+=y)>=mod)x-=mod;}
void Dec(int &x,int y){if((x-=y)<0)x+=mod;}
void Mul(int &x,int y){x=1ll*x*y%mod;}
int pw(int x,int y=mod-2){
    for(int v=1;;y>>=1,Mul(x,x)){
        if(!y)return v;
        if(y&1)Mul(v,x);
    }
}
int inv[_],C[_][_],Y[_][_],pre[_],suf[_];
int calc(int x,int k){
    pre[0]=suf[k+3]=1;
    for(int i=1;i<=k+2;++i)pre[i]=1ll*pre[i-1]*(x-i+mod)%mod;
    for(int i=k+2;i;--i)suf[i]=1ll*suf[i+1]*(x-i+mod)%mod;
    int val=0;
    for(int i=1;i<=k+2;++i){
        int v=1ll*pre[i-1]*suf[i+1]%mod*inv[i-1]%mod*inv[k+2-i]%mod*Y[k][i]%mod;
        if((k+2-i)&1)Dec(val,v);
        else Add(val,v);
    }
    return val;
}
int n,m,K,a[_],b[_];
int F[_],ans;
int main(){
    rd(n),rd(m),rd(K);--n;
    C[0][0]=inv[n+2]=1;
    for(int i=1;i<=n+2;++i){
        C[i][0]=C[i][i]=1;Mul(inv[n+2],i);
        for(int j=1;j<i;++j){
            C[i][j]=C[i-1][j];
            Add(C[i][j],C[i-1][j-1]);
        }
    }
    inv[n+2]=pw(inv[n+2]);
    for(int i=n+2;i;--i)inv[i-1]=1ll*inv[i]*i%mod;
    for(int k=0;k<=n;++k)
        for(int i=0;i<k+2;++i){
            Y[k][i+1]=Y[k][i];
            Add(Y[k][i+1],pw(i,k));
        }
    for(int i=1;i<=m;++i)rd(a[i]);
    for(int i=1;i<=m;++i)rd(b[i]),--b[i];
    for(int k=0;k<=n;++k){
        F[k]=C[n][k];
        for(int i=1;i<=m;++i){
            if(n-k-b[i]<0){F[k]=0;break;}
            int val=0;
            for(int p=0;p<=n-b[i];++p){
                int v=1ll*pw(a[i],p)*C[n-b[i]][p]%mod*calc(a[i],n-p)%mod;
                if((n-b[i]-p)&1)Dec(val,v);
                else Add(val,v);
            }
            Mul(val,C[n-k][b[i]]);
            Mul(F[k],val);
        }
    }
    for(int i=K;i<=n;++i){
        int val=1ll*C[i][K]*F[i]%mod;
        if((i-K)&1)Dec(ans,val);
        else Add(ans,val);
    }
    printf("%d\n",ans);
}
```
:::

caizi 女装！
