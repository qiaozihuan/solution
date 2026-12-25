[题目传送门](https://www.luogu.com.cn/problem/P13092)

形式化地，给定一棵树，你需要删除其中的一条边，使得分成的两棵树都是满二叉树，保证至少存在一个解。

观察发现，如果是根连叶，叶连叶，根连普通，普通连叶，普通连普通，那么必定有一个点度数为 $2$ 或者 $4$ 的点。

其中，度数为偶数的点只会有 $O(1)$ 个，因此暴力枚举断边判断。

```cpp
int rt2=0;
inline bool test(int x,int fa){
    int zj=1,cnt=0,sz=0;
    siz[x]=1;
    for(int y:g[x]){
        if(y==fa)continue;
        if(dt[x*n+y])continue;
        zj&=test(y,x);
        if(!sz)sz=siz[y];
        if(siz[y]!=sz)zj=0;
        siz[x]+=siz[y];
        cnt++;
    }
    return zj&&((cnt==2)||(cnt==0));
}
inline void dfs2(int x,int fa){
    if(deg[x]==2)return rt2=x,void();
    for(int y:g[x]){
        if(y==fa)continue;
        dfs2(y,x);
    }
}
inline bool check(int x,int ls){
    rt2=0;
    deg[x]--;deg[ls]--;
    if(!deg[x]){
        deg[x]++;deg[ls]++;
        return 1;
    }
    dfs2(x,ls);
    dt[x*n+ls]=1;
    dt[ls*n+1]=1;
    if(rt2==0){
        deg[x]++;deg[ls]++;
        dt[x*n+ls]=0;
        dt[ls*n+1]=0;
        return 0;
    }
    bool xx=test(rt2,0);
    rt2=0;
    deg[x]++;deg[ls]++;
    dt[x*n+ls]=0;
    dt[ls*n+1]=0;
    return xx;
}
```
在主函数里是这样：
```cpp
for(int i=1;i<=n;i++){
    if(deg[i]&1)continue;
    for(int y:g[i]){
        if(check(y,i)&&check(i,y)){
            ans=mp[i*n+y];
            break;
        }
    }
    if(ans)break;
}
if(ans){
    cout<<ans<<'\n';
    continue;
}
```
其中 `check(x,ls)` 表示，断掉边 $x-ls$ 之后以 $x$ 为根的树是否是满二叉树。

对于根对根的情况，我们考虑换根 DP。

设计 $zj_x$ 为以 $1$ 为根往下遍历，其中以 $x$ 为根的子树是否是满二叉树，如果是就存该满二叉树的深度，如果不是那就存 $0$。

显然一次 dfs 可以实现。
```cpp
inline int getzj(int x,int fa){
    int cnt=0,sz=0;
    zj[x]=1;
    siz[x]=1;
    for(int y:g[x]){
        if(y==fa)continue;
        int now=getzj(y,x);
        if(now==0)zj[x]=0;//如果子树不是满二叉树，那么x就不是。
        if(!sz)sz=siz[y];
        if(siz[y]!=sz)zj[x]=0;//如果俩子树大小不一样，那么x就不是。
        if(zj[x]!=0)zj[x]=now+1;//如果合法那么就继承子树的答案。
        siz[x]+=siz[y];
        cnt++;
    }
    if(cnt==2||cnt==0)return zj[x];//必须把是0或2个子树，否则不是满二叉树。
    else return 0;
}
```

设计 $dp_x$ 为以 **$x$ 的父亲** 为根，去掉以 $x$ 为根的子树之后是否为满二叉树，如果是就存该满二叉树的深度，如果不是那就存 $0$。

这一次也要一次 dfs 就可以实现。
```cpp
inline void getfg(int x,int fa){
    if(ans)return;//如果有答案了，那么不用跑了。
    int cnt=0;
    if(dp[x]&&zj[x])return ans=mp[x*n+fa],void();//如果二者都是满二叉树，那么就找到答案了。
    int lc=0,rc=0,ad=0;
    for(int y:g[x]){
        if(y==fa)continue;//最多只有三个子树，存一下
        if(!lc)lc=y;
        else if(!rc)rc=y;
        else if(!ad)ad=y;
        cnt++;
    }
    if(cnt==1){//如果只有一个子树，那么判断一下x是不是只根lc相连，如果是，那么dp[lc]等于1。
        dp[lc]=(siz[x]-siz[lc])==1;
        getfg(lc,x);
    }
    if(cnt==2){//如果以x为根的树是满二叉树，那么以dp[x]和zj[rc/lc]要相等。
        dp[lc]=dp[x]==zj[rc]?dp[x]+1:0;
        getfg(lc,x);
        dp[rc]=dp[x]==zj[lc]?dp[x]+1:0;
        getfg(rc,x);
    }
    if(cnt==3){//三个点，说明是1，那么捆绑任意两个子树判断是否是满二叉树即可。
        if(zj[lc]&&zj[rc]&&zj[lc]==zj[rc]){
            dp[ad]=zj[lc]+1;
            getfg(ad,x);
        }
        if(zj[lc]&&zj[ad]&&zj[lc]==zj[ad]){
            dp[rc]=zj[lc]+1;
            getfg(rc,x);
        }
        if(zj[rc]&&zj[ad]&&zj[rc]==zj[ad]){
            dp[lc]=zj[rc]+1;
            getfg(lc,x);
        }
    }
}
```
然后输出答案即可：

```cpp
#include<cstdio>
#include<algorithm>
#include<vector>
#include<unordered_map>
#define pii pair<int,int>
#define fi first
#define se second
#define N 142857
using namespace std;
int deg[N],zj[N];
int n,T,siz[N],rt=0,ans=0;
vector<int>g[N];
unordered_map<int,int>mp,dt;
bool test(int x,int fa){
	int zj=1,cnt=0,sz=0;
	siz[x]=1;
	for(int y:g[x]){
		if(y==fa)continue;
		if(dt[x*n+y])continue;
		zj&=test(y,x);
		if(!sz)sz=siz[y];
		if(siz[y]!=sz)zj=0;
		siz[x]+=siz[y];
		cnt++;
	}
	return zj&&((cnt==2)||(cnt==0));
}
int getzj(int x,int fa){
	int cnt=0,sz=0;
	zj[x]=1;
	siz[x]=1;
	for(int y:g[x]){
		if(y==fa)continue;
		int now=getzj(y,x);
		if(now==0)zj[x]=0;
		if(!sz)sz=siz[y];
		if(siz[y]!=sz)zj[x]=0;
		if(zj[x]!=0)zj[x]=now+1;
		siz[x]+=siz[y];
		cnt++;
	}
	if(cnt==2||cnt==0)return zj[x];
	else return 0;
}
int dp[N];
void getfg(int x,int fa){
	if(ans)return;
	int cnt=0;
	if(dp[x]&&zj[x])return ans=mp[x*n+fa],void();
	int lc=0,rc=0,ad=0;
	for(int y:g[x]){
		if(y==fa)continue;
		if(!lc)lc=y;
		else if(!rc)rc=y;
		else if(!ad)ad=y;
		cnt++;
	}
	if(cnt==1){
		dp[lc]=(siz[x]-siz[lc])==1;
		getfg(lc,x);
	}
	if(cnt==2){
		dp[lc]=dp[x]==zj[rc]?dp[x]+1:0;
		getfg(lc,x);
		dp[rc]=dp[x]==zj[lc]?dp[x]+1:0;
		getfg(rc,x);
	}
	if(cnt==3){
		if(zj[lc]&&zj[rc]&&zj[lc]==zj[rc]){
			dp[ad]=zj[lc]+1;
			getfg(ad,x);
		}
		if(zj[lc]&&zj[ad]&&zj[lc]==zj[ad]){
			dp[rc]=zj[lc]+1;
			getfg(rc,x);
		}
		if(zj[rc]&&zj[ad]&&zj[rc]==zj[ad]){
			dp[lc]=zj[rc]+1;
			getfg(lc,x);
		}
	}
}
int rt2=0;
void dfs2(int x,int fa){
	if(deg[x]==2)return rt2=x,void();
	for(int y:g[x]){
		if(y==fa)continue;
		dfs2(y,x);
	}
}
bool check(int x,int ls){
	rt2=0;
	deg[x]--;deg[ls]--;
	if(!deg[x]){
		deg[x]++;deg[ls]++;
		return 1;
	}
	dfs2(x,ls);
	dt[x*n+ls]=1;
	dt[ls*n+1]=1;
	if(rt2==0){
		deg[x]++;deg[ls]++;
		dt[x*n+ls]=0;
		dt[ls*n+1]=0;
		return 0;
	}
	bool xx=test(rt2,0);
	rt2=0;
	deg[x]++;deg[ls]++;
	dt[x*n+ls]=0;
	dt[ls*n+1]=0;
	return xx;
}
signed main(){
	scanf("%d",&T);
	while(T--){
		rt=0,ans=0;
		for(int i=1;i<=n;i++)g[i].clear(),deg[i]=0;
		scanf("%d",&n);
		mp.clear();
		dt.clear();
		for(int i=1;i<n;i++){
			int u,v;
			scanf("%d%d",&u,&v);
			g[u].push_back(v);
			g[v].push_back(u);
			deg[u]++;
			deg[v]++;
			mp[u*n+v]=i;
			mp[v*n+u]=i;
		}
		for(int i=1;i<=n;i++){
			if(deg[i]&1)continue;
			for(int y:g[i]){
				if(check(y,i)&&check(i,y)){
					ans=mp[i*n+y];
					break;
				}
			}
			if(ans)break;
		}
		if(ans){
			printf("%d\n",ans);
			continue;
		}
		getzj(1,0);
		getfg(1,0);
		printf("%d\n",ans);
	}
	return 0;
}
```
但是
![](https://asset.gitblock.cn/Media?name=0140084595276BFBA0A4DFB9A6ECCF4F.png)

为什么，因为原题时限 $4000ms$ 但是本题只有 $1000ms$。

卡常吧,把 `unordered_map` 改掉：

感谢 @[WatPz](https://www.luogu.com.cn/user/483780) 帮我卡常
```cpp
#include <bits/stdc++.h>
#define pii pair<int, int>
#define fi first
#define se second
#define N 442857
using namespace std;
int deg[N], zj[N];
int n, T, siz[N], rt = 0, ans = 0;
vector<pair<int, int>> g[N];
int dp[N];
bool del[N << 1], del2[N];
// 换根部分，zj[x]以x为根，最深的满二叉，如果不是那就是0
// 记录dp[u]表示u的父亲为根除当前子树能不能是满的
inline int getzj(int x, int fa)
{
    int cnt = 0, sz = 0;
    zj[x] = 1;
    siz[x] = 1;
    for (auto [y, ii] : g[x])
    {
        if (y == fa) continue;
        int now = getzj(y, x);
        if (now == 0) zj[x] = 0;
        if (!sz) sz = siz[y];
        if (siz[y] != sz) zj[x] = 0;
        if (zj[x] != 0) zj[x] = now + 1;
        siz[x] += siz[y];
        cnt++;
    }
    if (cnt == 2 || cnt == 0)
        return zj[x];
    else
        return 0;
}
inline void getfg(int x, int fa, int id)
{
    if (ans) return;
    int cnt = 0;
    if (dp[x] && zj[x]) return ans = id, void();
    int lc = 0, rc = 0, ad = 0;
    int i1, i2, i3;

    for (auto [y, ii] : g[x])
    {
        if (y == fa) continue;
        if (!lc)
            lc = y, i1 = ii;
        else if (!rc)
            rc = y, i2 = ii;
        else if (!ad)
            ad = y, i3 = ii;
        cnt++;
    }
    if (cnt == 1)
    {
        dp[lc] = (siz[x] - siz[lc]) == 1;
        getfg(lc, x, i1);
    }
    if (cnt == 2)
    {
        dp[lc] = dp[x] == zj[rc] ? dp[x] + 1 : 0;
        getfg(lc, x, i1);
        dp[rc] = dp[x] == zj[lc] ? dp[x] + 1 : 0;
        getfg(rc, x, i2);
    }
    if (cnt == 3)
    {
        if (zj[lc] && zj[rc] && zj[lc] == zj[rc])
        {
            dp[ad] = zj[lc] + 1;
            getfg(ad, x, i3);
        }
        if (zj[lc] && zj[ad] && zj[lc] == zj[ad])
        {
            dp[rc] = zj[lc] + 1;
            getfg(rc, x, i2);
        }
        if (zj[rc] && zj[ad] && zj[rc] == zj[ad])
        {
            dp[lc] = zj[rc] + 1;
            getfg(lc, x, i1);
        }
    }
}
// 这部分是暴力特判
int rt2 = 0;
inline bool test(int x, int fa)
{
    int zj = 1, cnt = 0, sz = 0;
    siz[x] = 1;
    for (auto [y, ii] : g[x])
    {
        if (y == fa) continue;
        if (del[ii] || (del2[x] && y == 1)) continue;
        zj &= test(y, x);
        if (!sz) sz = siz[y];
        if (siz[y] != sz) zj = 0;
        siz[x] += siz[y];
        cnt++;
    }
    return zj && ((cnt == 2) || (cnt == 0));
}
inline void dfs2(int x, int fa)
{
    if (deg[x] == 2) return rt2 = x, void();
    for (auto [y, ii] : g[x])
    {
        if (y == fa) continue;
        dfs2(y, x);
    }
}
inline bool check(int x, int ls, int id)
{
    rt2 = 0;
    deg[x]--;
    deg[ls]--;
    if (!deg[x])
    {
        deg[x]++;
        deg[ls]++;
        return 1;
    }
    dfs2(x, ls);
    del[id] = 1;
    del2[ls] = 1;
    if (rt2 == 0)
    {
        deg[x]++;
        deg[ls]++;
        del[id] = 0;
        del2[ls] = 0;
        return 0;
    }
    bool xx = test(rt2, 0);
    rt2 = 0;
    deg[x]++;
    deg[ls]++;
    del[id] = 0;
    del2[ls] = 0;
    return xx;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> T;
    while (T--)
    {
        rt = 0, ans = 0;
        for (int i = 1; i <= n; i++)
            g[i].clear(), deg[i] = 0; //,f[i]=0;
        cin >> n;
        for (int i = 1; i < n; i++)
        {
            int u, v;
            cin >> u >> v;
            g[u].emplace_back(v, i);
            g[v].emplace_back(u, i + n);
            deg[u]++;
            deg[v]++;
        }

        for (int i = 1; i < n; i++)
        {
            del[i] = 0;
            del[i + n] = 0;
        }

        for (int i = 1; i <= n; i++)
        {
            del2[i] = 0;
        }

        for (int i = 1; i <= n; i++)
        {
            if (deg[i] & 1) continue;
            for (auto [y, ii] : g[i])
            {
                if (check(y, i, ii < n ? ii + n : ii - n) && check(i, y, ii))
                {
                    ans = ii;
                    break;
                }
            }
            if (ans) break;
        }
        if (ans)
        {
            if (ans > n) ans -= n;
            cout << ans << '\n';

            continue;
        }
        getzj(1, 0);
        getfg(1, 0, 0);

        if (ans > n) ans -= n;
        cout << ans << '\n';
    }
    return 0;
}
```
![](https://asset.gitblock.cn/Media?name=5D185F8E3F7A1F170FE5EF44D7A0A818.png)
