也就是要生成一个边双。考虑耳分解，每次添加耳生成边双。看数据范围容易想到状压实现。

如果我们每次枚举子集转移的话，复杂度是 $3^n$ 多一坨，比较不牛。考虑逐点转移，那么我们需要区分已有边双的点和尚未完成的耳的点，直接状压还是 $3^n$ 的，但很巧妙的是我们只需要给尚未完成的耳钦定一个终点就无需区分上述两种已经过点了，于是做到 $O(2^nn^3)$。

具体地，我们维护 $f(S)$ 表示点集 $S$ 生成边双的答案，$g(S,x,z)$ 表示点集 $S$ 是一个边双多一个未完成耳，耳当前最后一个为 $x$，耳的终点为 $z$。转移是容易的。但要考虑两种特殊情况，一种是在当前边双上单独加一条边，显然更劣不用考虑；另一种是添加的耳只有一个新点并且是闭合耳，那么一条边只能用一次应当选用最小边和次小边计算贡献，需要特殊处理。

代码中特殊处理具体实现方法借鉴了其他题解。

```cpp
void MAIN(){
    read(n,m);
    repl(i,0,n)repl(j,0,n)e[i][j]=e2[i][j]=inf;
    repl(i,0,m){
        int x,y,c;read(x,y,c);--x,--y;
        if(c<e[x][y])e2[x][y]=e[x][y],e[x][y]=c;
        else chmin(e2[x][y],c);
        e[y][x]=e[x][y],e2[y][x]=e2[x][y];
    }
    MSET(f,0x3f),MSET(g,0x3f);
    f[1]=0;repl(s,1,(1<<n)-1){
        if(f[s]<inf){
            repl(x,0,n)if(s>>x&1)repl(y,0,n)if(s>>y&1^1&&e[x][y]<inf){
                chmin(f[s|1<<y],f[s]+e[x][y]+e2[y][x]);
                repl(z,0,n)if(s>>z&1)chmin(g[s|(z==x)<<y][y][z],f[s]+e[x][y]);
            }
        }
        repl(x,0,n)repl(z,0,n)if(g[s][x][z]<inf)repl(y,0,n)if(s>>y&1^1)chmin(g[s|1<<x][y][z],g[s][x][z]+e[x][y]);
        repl(x,0,n)repl(z,0,n)if(g[s][x][z]<inf&&s>>x&1^1)chmin(f[s|1<<x],g[s][x][z]+e[x][z]);
    }
    f[(1<<n)-1]<inf?put(f[(1<<n)-1]):put("impossible");
}
```
