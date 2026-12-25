下文所有讨论均在循环意义下，在实现时将 $D\times D$ 的矩形复制为 $2D\times 2D$ 即可。

考虑如果没有 $B$ 类限制，那么这是一个很简单的双指针。但是有了这个东西之后，就比较困难，因为在这个问题或限制比与限制难刻画多了。

那么正难则反。因为我们没有覆盖的区域也是一个区间，所以我们可以考虑如下的对偶问题：有一个 01 矩阵，初始全 $0$， 然后一个 A 类限制 $(x,y)$ 会将第 $x$ 行和第 $y$ 列置 $1$，一个 $B$ 类限制 $(x,y)$ 会将点 $(x,y)$ 置一。我们需要对于每一个自然数 $c$，找到最大 $f(c)$ 满足矩阵下存在 $c\times f(c)$ 的矩形且矩形内部全 $0$。

理解一下实际意义：如果矩形的横坐标区间是 $[l,r]$，那么代表编号在 $[l,r]$ 内的行在原问题中是没有被覆盖的；列是同理的。

那么为了求出 $f(c)$，我们对每一个坐标让它尽可能贡献大的 $c$：找到它往上的极长 $0$ 段，然后往左右尽可能扩展。感性理解一下正确性：首先其不可能贡献更大的 $c$，其次如果要贡献更小的 $c$，那么在其左右两侧被“阻拦”的位置贡献显然不会更劣。单调栈可以轻松处理的。最后对 $f(c)$ 作后缀 $\max$ 即可。

有一个 corner case：如果我们在原问题中将所有行（所有列）覆盖了，那么这在转化后的问题里是体现不出来的。于是我们讨论一下这两种情况

- 如果选了所有行：那么此时 $B$ 类限制一定满足，只需要考虑 $A$ 类限制，因此将所有点按 $P_i$ 升序排序，那么令 $mx=\max_i P_i-P_{i-1}$，那么用 $(D,D-mx)$ 去计算代价即可。
- 如果选了所有列：同理，不过不需要额外处理，在枚举 $c$ 时，将其枚举上界改为 $\max Q_i-Q_{i-1}$ 即可。

需要滚动数组防止 MLE。

```cpp
const int N=5050;
int c0,c1,n,m,tagl[N],tagc[N],h[N<<1],f[N],L[N<<1],R[N<<1],st[N<<1],top;
vector<int> ban[N];
inline ll calc(ll w,ll h){
    return w*h;
}
void solve(){
    top=0;
    For(i,0,2*m-1){
        while(top && h[st[top]]>=h[i]) --top;
        L[i]=(top ? st[top]+1 : 0);
        st[++top]=i;
    }
    top=0;
    Down(i,2*m-1,0){
        while(top && h[st[top]]>=h[i]) --top;
        R[i]=(top ? st[top]-1 : 2*m-1);
        st[++top]=i;
    }
    For(i,0,2*m-1)
        if(h[i])
            ckmx(f[h[i]],R[i]-L[i]+1);
}
int ax[550000],ay[550000],mxx;
int main(){
    c0=read(),c1=read(),n=m=read();
    For(i,1,c0){
        int x,y;
        x=read(),y=read();
        tagc[x]=1,tagl[y]=1;
        ax[i]=x,ay[i]=y;
    }
    sort(ay+1,ay+c0+1);
    sort(ax+1,ax+c0+1);
    For(i,2,c0) ckmx(f[0],ay[i]-ay[i-1]-1);
    ckmx(f[0],m-ay[c0]+ay[1]-1);
    For(i,2,c0) ckmx(mxx,ax[i]-ax[i-1]-1);
    ckmx(mxx,n-ax[c0]+ax[1]-1);
    For(i,1,c1){
        int x,y;
        x=read(),y=read();
        ban[x].ep(y);
    }
    For(i,0,2*n-1){
        int c=i%n;
        if(tagc[c]){
            For(j,0,2*m-1) h[j]=0;
            continue;
        }
        For(j,0,2*m-1) h[j]=(tagl[j%m] ? 0 : h[j]+1);
        for(int x : ban[c]) h[x]=h[x+m]=0;
        solve();
    }
    Down(i,n-1,1)
        ckmx(f[i],f[i+1]);
    ll ans=Inf;
    For(i,0,mxx)
        ckmn(ans,calc(n-i,m-f[i]));
    printf("%lld\n",ans);
}
```
