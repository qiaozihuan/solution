upd on 2026-10-5：修复了 $\LaTeX$ 的锅。

[题目链接](https://www.luogu.com.cn/problem/P12320)

看到了 dfs 深度序列，那么我们考虑刻画一个合法的深度序列，那么要求 $a_i\le a_{i-1}+1$，还要求 $1-[i=1]\le a_i<i$。

这个 $a_{i-1}+1$ 很难办，我们可以变成 $i-a_i\ge (i-1)-a_{i-1}$，则 $0<i-a_i<i-1+[i=1]$。

我们考虑最近的两个已知位置中间连续的一段 $-1$。那么我们这一段 $-1$ 相当于从 $(l,l-a_l)$ 向上或向右走到 $(r,r-a_r)$，要求不能经过 $y = x-1$ 这一条直线（$i-1$ 除外），而且我们要求第一步必须是横着走出去，不然就有 $r-l+1$ 个位置可以决策了。

然后这个东西平移一下格路计数即可，复杂度 $\mathcal O(n)$。

注意无解需要额外判断。

:::info[核心代码]
```cpp
int calc(int w,int h,int b){
	if(h>b+w) return 0;
	return (C(w+h,h)-C(w+h,w+b)+mod)%mod;
}
```
```cpp
for(int i=1;i<=n;++i){  
    if(~a[i]&&(a[i]>=i)){  
        write(0);  
        return 0;  
    }  
}  
a[1] = 0;  
a[n+1] = 1;  
int lst = 1,pos = 1,ans = 1;  
for(int i=2;i<=n;++i){  
    if(~a[i]){  
        ans = 1ll*ans*calc(i-pos-1,i-a[i]-lst,a[pos]+1)%mod;  
        lst = i-a[i];  
        pos = i;  
    }  
}  
ans = 1ll*ans*calc(n+1-pos-1,n+1-a[n+1]-lst,a[pos]+1)%mod;
```
:::

:::info[总结]
格路计数基础应用题。

虽然我不会。
:::
