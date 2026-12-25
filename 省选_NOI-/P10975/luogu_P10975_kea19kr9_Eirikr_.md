我来写一发 dfs+刷表法。

首先我们还是按照状态压缩的流程，有 $f_{i,j}$ 表示：目前填到第 $i$ 行，且该行的状态为 $j$。

那么我们怎么样定义状态呢？我们定义每个矩形的最后一行为 $0$，其余为 $1$。具体来说，两种矩形我们分别表示为 $\begin{bmatrix} 0 ~0\end{bmatrix}$ 和 $\begin{bmatrix}1 \\0 \end{bmatrix}$。



那么当枚举到当前行 $i$，我们要枚举一下上一行的状态 $j$，然后看在 $j$ 的状态下，第 $i$ 行可能的状态有那些。这里我们用 dfs 搜索出第i行可能的状态，然后从 $f_{i-1,j}$ 转移即可。

具体来说，搜索时传入一下参数：

- 当前行，上一行的状态，当前列，当前行考虑到当前列时的状态。

在填状态的时候，考虑上一行的当前列的状态：

- 如果是 $1$，那么这里只能填 $0$。

- 如果是 $0$，这里可以填 $1$，也可以填 $0$（此时我们要考虑下一个位置是否可填 $0$，如果不行，那么这里也不可以填；如果可以，填了之后直接跳到下下列）。

对于最后一行的边界，我们直接取 $f_{n,0}$ 为答案即可。不用顾及有矩形长出来的情况。

```C++

itn f[14][10004];

int getw(int x,int k){
    return x&(1<<k)?1:0;
}

void dfs(itn x,int pre,int y,itn now){
    if(y==-1){
        f[x][now]+=f[x-1][pre];
        return ;
    }

    int cur=pre&(1<<y)?1:0;
    if(cur){
        dfs(x,pre,y-1,now<<1);
    }else{
        dfs(x,pre,y-1,now<<1|1);
        if(y>0&&getw(pre,y-1)==0)dfs(x,pre,y-2,now<<2);
    }
}


void solve(){
    itn n=rd,m=rd;
    if(n+m==0)exit(0);

    memset(f,0,sizeof f);

    f[0][0]=1;
    for(int i=1;i<=n;i++){
        for(int j=0;j<(1<<m);j++){
            dfs(i,j,m-1,0);
        }
    }
    cout<<f[n][0]<<endl;
}

```


做了本题可以看 [CEOI2002] Bugs Integrated,Inc. 也是一样的做法。（致审核~：那个小数点不是句号，是题目名带的）

本文同步发于：[oi-beats/状态压缩](https://ntsc-yrx.github.io/oi-beats/site/%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%92/%E7%8A%B6%E5%8E%8BDP/)，[个人博客/状态压缩](https://flowus.cn/ntsc/share/60456607-3106-48b4-93ac-cec48858ae26?code=3L02QC
)
