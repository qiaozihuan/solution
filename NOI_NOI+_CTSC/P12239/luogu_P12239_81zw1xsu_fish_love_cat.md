题意省流：

> $$
> \begin{cases}
> x+y=n\\
> 2^{n+x}\equiv a\pmod{998244353}\\
> 2^{n+y}\equiv b\pmod{998244353}
> \end{cases}
> $$
>
> 给定 $a,b$，求使方程存在解的最小 $n$。

---

:::error[错解]{open}
不难合并起来变形成：

$$8^n\equiv ab\pmod{998244353}$$

~~直接 bsgs……？~~

欸但是这个不一定能拆出合理的 $x,y$，有可能出来负数。
:::

---

那就考虑把后两个式子分别做一遍 bsgs，于是得到了：

$$
\begin{cases}
n+x\equiv a'\pmod{M}\\
n+y\equiv b'\pmod{M}
\end{cases}
$$

这里的 $M$ 是满足 $2^M\equiv1\pmod{998244353}$ 的最小正整数，也就是 $2$ 的阶。

改写一下式子，于是变成：

$$3n=a'+b'+(i+j)M$$

解合法的话就依然是要保证 $n\le a'+iM$ 以及 $n\le b'+jM$。然后我们注意到 $M=499122176$ 和 $3$ 互质。

然后你对着这个值域看一眼发现，$0\le i+j\le 4$ 这里面必存在至少一对 $(i,j)$ 是合法的，然后这也最小化了 $n$。

证明的话大概就是对着模 $3$ 的余数分讨一下然后分别构造一下，于是这里可以直接暴力枚举，然后还可以根据 $M$ 和 $3$ 互质来剪枝。反正这部分是 $O(1)$ 的。

于是瓶颈在于前面的 bsgs，单次时间复杂度 $O(\sqrt p)$，完结撒花！

---

等等总体复杂度 $O(T\sqrt p)$？？？爆炸？？？

有一些丑陋的毛毛虫火箭做法，略去不提。考虑复习 [bsgs](https://www.luogu.com.cn/article/88r38jdv) 怎么做的。

你发现这里是固定底数的，所以你可以在多测之前预处理大步走出来的所有值，每次测试以内去暴力跑小步然后再到哈希表里查询。

假设步长是 $B$，那么复杂度其实是 $O(\frac{p}B+TB)$，于是调调块可以平衡到 $O(\sqrt{Tp})$，这就能过了。取 $B=100$ 即可。

深刻啊原来可以这样子的。

---

但是还是过不去，如果你是 `umap` 玩家的话，你发现样例要跑 1.6s 急哭了。

但是你找一个同学偷一个手写的哈希表就可以过了（）

样例只跑了 200ms 吓哭了。

```cpp
// zjhs hashtable orz orz orz
void solve(){
    int a,b;
    cin>>a>>b;
    int x=1e9,y=1e9;
    int inv=M+1;
    for(int i=0;i<B;i++){
        if(mp.Find(a))
        x=min((mp.Find(a)-1)*B+i,(ull)x);
        if(mp.Find(b))
        y=min((mp.Find(b)-1)*B+i,(ull)y);
        a=a*inv%MOD;
        b=b*inv%MOD;
    }
    if(x==1e9||y==1e9){
        cout<<"-1\n";
        return;
    }
    for(int i=0;i<=4;i++)
    for(int j=0;j<=i;j++)
    if((i*M+x+y)%3==0){
        int flc=(i*M+x+y)/3;
        if(y+j*M>=flc&&x+(i-j)*M>=flc){
            cout<<flc<<'\n';
            return;
        }
    }
    cout<<"-1\n";
}
signed main(){
    int qwq=qpow(2,B);
    int lst=qwq;
    mp.Insert(1,1);
    for(int i=B,j=2;i<=M;i+=B,j++){
        mp.Insert(lst,j);
        lst=lst*qwq%MOD;
    }
    int t;
    cin>>t;
    while(t--)solve();
    return 0;
}
// I'll follow you anywhere
// If you push me away and leave, I'll make a fuss right here
// Don't say that you don't want me to cry, just stay here
// Don't wanna hear you're sorry, I didn't hear anything
// I'm lost in summer

// I'll follow you anywhere
// If you're trying to be mean on purpose, I don't care
// I'll turn into a ghost, haunt you in your nightmares
// Stop saying that you're sorry, I didn't hear anything
// I'm lost in summer
```
