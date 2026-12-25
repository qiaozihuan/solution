题意：你要招聘一些工人，工人的工资 $p_i$ 与工资比例系数（输入给出）$q_i$ 要满足 $\frac{p_i}{q_i}$ 相等。同时每个工人有最低工资限制 $s_i$（输入给出）。你有 $w$ 元，最大化工人数量同时最小化你的花费，输出招聘的工人。

如果你要招聘一些工人，花费最小肯定是满足 $\frac{s_i}{q_i}$ 最大的工人后按比例分配。把工人按照 $\frac{s_i}{q_i}$ 排序后枚举要选取的 $\frac{s_i}{q_i}$ 的工人，剩下的工人不段取 $q_i$ 小的直到没钱。可以用线段树维护 $q_i$ 的前缀和，线段树二分出结果。

```cpp
#include<bits/stdc++.h>
#define int long long
#define lf long double
using namespace std;

const int N = 5e5 + 10;

int s[N], q[N], p[N], pp[N], x[N];
int cnt[N*4], sum[N*4];
inline void upd(int p){cnt[p]=cnt[p*2]+cnt[p*2+1];sum[p]=sum[p*2]+sum[p*2+1];}

void ch(int p, int L, int R, int x, int y)
{
	if(L==R) return cnt[p]++, sum[p] += y, void();
	int mid = L + R >> 1;
	if(x<=mid) ch(p*2,L,mid,x,y);
	else ch(p*2+1,mid+1,R,x,y);
	upd(p);
}

pair<int,int>find(int p, int L, int R, int rest)
{
	if(L==R) return make_pair(0,0);
	int mid = L + R >> 1;
	if(sum[p*2]<=rest)
	{
		pair<int,int> a = find(p*2+1,mid+1,R,rest-sum[p*2]);
		a.first += cnt[p*2], a.second += sum[p*2];
		return a; 
	}
	return find(p*2,L,mid,rest);
}

signed main()
{
	int n, w, i, ans = 0, u = 0;
	lf anp = 0;
	scanf("%lld%lld", &n, &w);
	for(i=1;i<=n;i++) scanf("%lld%lld", &s[i], &q[i]);
	for(i=1;i<=n;i++) p[i] = x[i] = i;
	sort(&p[1],&p[n]+1,[](int a,int b){return q[a]<q[b];});
	for(i=1;i<=n;i++) pp[p[i]] = i;
	for(i=1;i<=n;i++) p[i] = pp[i];
	sort(&x[1],&x[n]+1,[](int a,int b){return (lf)s[a]/q[a]<(lf)s[b]/q[b];});
	for(i=1;i<=n;i++)
	{
		if(s[x[i]]<=w)
		{
			pair<int,int>a = find(1,1,n+1,(w-s[x[i]])/((lf)s[x[i]]/q[x[i]]));
			lf se = (lf)a.second * s[x[i]] / (lf)q[x[i]];
			if(a.first+1>ans||(a.first+1==ans&&se+s[x[i]]<anp)) ans = a.first + 1, anp = se + s[x[i]], u = i;
			ch(1,1,n+1,p[x[i]],q[x[i]]);
		}
	}
	printf("%lld\n", ans);
	printf("%lld", x[u]);
	sort(&x[1],&x[u-1]+1,[](int a,int b){return q[a]<q[b];});
	for(i=1;i<=ans-1;i++) printf("\n%lld", x[i]);
	return 0;
}
```
