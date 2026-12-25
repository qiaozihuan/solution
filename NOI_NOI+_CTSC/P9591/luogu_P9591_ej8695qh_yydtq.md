### 前言
我认为有紫，难度较高且细节较多。

感觉确定性做法很难，但因为我想冲无伤 AK 就一直在推确定性（结果因为 C 卡评测机波动没了）。

但我最后为了避免推导选择了打表。

所以是不带证明的确定性。

但我依旧认为难度和喵了个喵有得一拼。

当然这道题出的是真的好，给出题人点赞！

### 打表

首先这个表是必须要打的，标算也对 $n\le3$ 进行了特判，而手动特判很明显比小范围特判更容易出错。

设 $f_{x,k}$ 表示 $x$ 个数字凑出 $k$ 所需要的 $n$ 的最小值，枚举最后一个数可以做到 $O(n^3)$ 转移。

```cpp
memset(f,0x3f,sizeof(f));
f[0][0]=0;
for(x=1;x<128;++x)
    for(y=0;y<128;++y)
       for(k=1;k<128;++k)
            if(f[x-1][y^k]<k){
                f[x][y]=k;break;
            }
for(x=1;x<128;++x)
   for(y=1;y<128;y=(y<<1)+1)
      printf("%d%c",f[x][y]," \n"[y==128-1]);
```

考虑当 $n\le127$ 时如何暴力求答案，显然是 $f_{m,t}\le n$ 时有解，其中 $t=2^{\lfloor\log_2n\rfloor+1}-1$。

发现 $f_{m,15}$ 的表是这样的：
```
15,8,8,8,8,8,8,10,10,12,12,15,15,14
```

### 解决问题

这个规律已经很明显了，我们将 $n$ 赋值为 $f_{m,t}$（只有 $f_{m,t}\le n$ 时有解） 之后，若 $m=1$，则直接输出 $t$，若 $n=\dfrac t2$，则 $\dfrac t2$ 必选，然后化归到了 $(\dfrac t2,\dfrac t2,m-1)$ 的问题。

剩余的情况，都有 $m\ge n-2$，我们可以枚举一个不选的数字，求出另一个数字，看是否合法。

代码：
```cpp
int sol(int n,int m){
    if(m<0||m>n)return 0;
    int i,t=(1<<__lg(n)+1)-1;
    if(t<=31){
        if(f[m][t]>n)return 1;
        for(i=m;i;t^=f[i--][t])
            printf("%d ",f[i][t]);
        return 0;
    }if(m==1){
        if(n==t){
            printf("%d ",n);return 0;
        }return 1;
    }if(m<=(t>>1)){
        if(sol(t>>1,m-1))return 1;
        printf("%d ",t+1>>1);
        return 0;
    }if(m==t)return 1;
    if(m==t-1){
        if(n<t-1)return 1;
        for(i=1;i<=m;++i)printf("%d ",i);
        return 0;
    }if(m==t-2){
        if(n<t)return 1;
        for(i=2;i<=t;++i)
            if(i!=t-1)printf("%d ",i);
        return 0;
    }if(m==t-3){
        if(n<t)return 1;
        for(i=3;i<=t;++i)
            if(i!=t-3)printf("%d ",i);
        return 0;
    }
    int lm=(m+2>>1)<<1;
    if(n<lm)return 1;
    n=lm;
    if(m==n-1){
        int i,k=t;
        for(i=1;i<=n;++i)k^=i;
        if(k<1||k>n)return 1;
        for(i=1;i<=n;++i)if(i!=k)printf("%d ",i);
        return 0;
    }
    if(m==n-2){
        int i,x,y,k=t;
        for(i=1;i<=n;++i)k^=i;
        if(!k)return 1;
        for(i=1;i<=n;++i)
            if((i^k)>=1&&(i^k)<=n)
                {x=i,y=i^k;break;}
        for(i=1;i<=n;++i)
            if(i!=x&&i!=y)printf("%d ",i);
        return 0;
    }
}
```
应当说这能一遍过真的是奇迹！

### 后记

看来我构造题是真的做得不够多，要是打 CF 也用两个小时就完了。

看来许多 `Ad-hoc` 的题目都可以通过小范围规律、打表、随机化来解决，这似乎也算是一种通解。
