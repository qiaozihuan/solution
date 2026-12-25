状压枚举每个节点的状态复杂度是 $O(2^{2^{n}-1})$，可以过掉 $20$ 分。既然我们可以枚举祖先状态，通过祖先状态来算出当前贡献，我们就可以 $\text{dp}$ 了。注意到限制条件在叶子节点的打仗人数，不妨将叶子节点的打仗人数纳入状态。设 $f_{u,i}$ 表示节点编号为 $u$ ，子树中叶子节点中有 $i$ 个人打仗的最大贡献，便有 $f_{u,i+j} \Leftarrow \max(f_{u,i+j},f_{u<<1,i} + f_{u<<1|1,j})$，即从左右子树汇总答案。

然后只需要 $\text{dfs}$ 往下推的时候推两次不同的当前状态，推到叶子节点计算总答案，复杂度可类比线段树，为 $O(2^{n-1}\log 2^{n-1})$。再往上传，每次按照上式 $O(m^2)$ 算一下值，不断上推到根节点，在根上取最大值就完了。

```cpp
#define lson(x) x<<1
#define rson(x) x<<1|1
void dfs(int x,int s,int siz)
{
    for(int i{};i<=siz;i++) f[x][i] = 0;
    if(siz == 1)
    {
        for(int i{1};i<=n-1;i++)
            if((s >> (i-1)) & 1) f[x][1] += val1[x][i];
            else f[x][0] += val0[x][i];
        return;
    }
    for(int now{};now<=1;now++)
    {
        dfs(lson(x),s<<1|now,siz>>1),dfs(rson(x),s<<1|now,siz>>1);
        for(int i{};i <= min(siz,m);i++)
        for(int j{};j <= min(siz,m);j++)
            f[x][i+j] = max(f[x][i+j],f[lson(x)][i]+f[rson(x)][j]);
    }
}

signed main()
{
	#ifdef LOCAL
	freopen("in.in","r",stdin);
	#endif
 	n = read(),m = read();
    for(int i{qp(2,n-1)};i < qp(2,n);i++)
        for(int j{1};j < n;j++) val1[i][j] = read();
    for(int i{qp(2,n-1)};i < qp(2,n);i++)
        for(int j{1};j < n;j++) val0[i][j] = read();
    dfs(1,0,qp(2,n)-1);
    for(int i{};i<=m;i++)
        ans = max(f[1][i],ans);
    writeln(ans);
    return 0;
}
```
