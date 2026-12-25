很牛的思维题。

考虑当进入一个点时，无论这个点初始指向哪里，从该点退出时，该点显然指向父亲。故一个点进出过一次后，以后肯定永远指向父亲，最终形成一个所有点都指向父亲的局面（除了根）。此后，行走序列即欧拉游走序，可以容易地查询；重点放在维护形成该局面前的情况。

定义从 $1$ 出发再回到 $1$ 为一轮，$\mathcal O(n)$ 轮后即到达循环局面。

考虑维护每一轮的状态。当进入一个点时，它扩展的肯定是顺时针下，靠后的一段儿子，显然可以预处理出来。据此也容易发现，每一轮的结果都是欧拉游走序的一个子序列，因此只需在这个序列上维护插入操作，直到整个序列都被插入。

插入的过程就是按顺序跳过已经更新过的点，然后扩展相应的儿子。可用连续段并查集维护做到严格线性。

询问可以离线下来排序，当在并查集上跳过一段时，把这一段的询问处理掉即可。

时间复杂度 $\mathcal O(n+q\log q)$，瓶颈在排序。

[AC record](https://www.luogu.com.cn/record/219377151)

```cpp
int n, m, tot, qcnt = -1, pa[MAXN], seq[MAXN], ans[MAXN], vis[MAXN], nxt[MAXN], fid[MAXN];
vector <int> to[MAXN], pos[MAXN]; pll qu[MAXN];

il void dfs(int x, int p) {
    int id = -1, len = to[seq[tot++] = x].size();
    rep1(i, 0, len - 1) if (to[x][i] == p) id = i;
    fid[x] = id;
    rep1(i, 2, len + (x == 1)) dfs(to[x][(++id) %= len], x), seq[tot++] = x;
}

il int fpa(int x) {
    return x ^ pa[x] ? pa[x] = fpa(pa[x]) : x;
}

int main() {
    read(n, m);
    rep1(i, 1, n) {
        to[i].resize(read());
        for (auto &v : to[i]) read(v);
        to[i].eb(to[i][0]); to[i].erase(begin(to[i]));
    } dfs(1, 0); --tot; vis[1] = 1;
    rep2(i, tot, 0) pos[seq[i]].eb(i);
    rep1(i, 0, tot) {
    	if (vis[seq[i]]) pa[i] = i + 1, ++qcnt;
    	else pa[i] = i, vis[seq[i]] = 1, nxt[i] = pos[seq[i]][fid[seq[i]]];
	} pa[tot] = tot;
    rep1(i, 1, m) read(qu[qu[i].snd = i].fst);
    sort(qu + 1, qu + 1 + m); int qid = 0; ll psum = 0;
    while (qcnt ^ tot) {
        int nw = 0;
        while (nw <= tot) {
            int to = fpa(nw), len = to - nw;
            while (qid < m && psum + len >= qu[qid + 1].fst) ++qid, ans[qu[qid].snd] = seq[nw + qu[qid].fst - psum];
            psum += len;
            if (to == tot) break;
            pa[to] = to + 1, ++qcnt;
			nw = nxt[to];
        }
    }
    while (qid < m) {
        qu[++qid].fst -= psum;
        ans[qu[qid].snd] = seq[(qu[qid].fst - 1) % tot + 1];
    }
    rep1(i, 1, m) printf("%d\n", ans[i]);
    return 0;
}
```
