对两个品种分别计算乘起来。

$f(S)$ 表示集合 $S$ 内部互换的方案数。转移的话考虑每次找个置换环出来。$g(S)$ 表示集合 $S$ 是个置换环的方案数。$g(S,x,y)$ 记录起点和终点的话会炸掉，但我们实际上不在乎起点，因此钦定 $S$ 中最小点为起点即可做到 $O(n^22^n)$。

统计一下 $g(S)$ 最后转移 $f$ 是 $O(3^n)$ 的。做完了。
```cpp
il void MAIN(){
    cin>>n;
    repl(i,0,n)repl(j,0,n)cin>>ls[i][j],--ls[i][j];
    sto int to[N][N];
    repl(i,0,n)repl(j,0,n){
        to[ls[i][j]][i]=1;
        if(ls[i][j]==i)break;
    }
    sto ll f[1<<N],g[1<<N][N];
    repl(i,0,n)g[1<<i][i]=1;
    sto int lg[1<<N];repl(i,0,n)lg[1<<i]=i;
    repl(s,1,1<<n)for(int t=s^s&-s;t;t^=t&-t){
        int x=lg[t&-t];
        for(int r=s^t&-t;r;r^=r&-r){
            int y=lg[r&-r];
            if(to[y][x])g[s][x]+=g[s^t&-t][y];
        }
    }
    sto ll h[1<<N];
    repl(s,1,1<<n)for(int t=s;t;t^=t&-t){
        int x=lg[t&-t];
        if(to[x][lg[s&-s]])h[s]+=g[s][x];
    }
    f[0]=1;
    repl(s,1,1<<n)for(int t=s;t;t=t-1&s)if(t&s&-s)f[s]+=f[s^t]*h[t];
    cin>>q;
    rep(i,1,q){
        sto char ch[N];
        int s0=0,s1=0;
        repl(i,0,n)cin>>ch[i],(ch[i]=='H'?s0:s1)|=1<<i;
        put(f[s0]*f[s1]);
    }
}
```
