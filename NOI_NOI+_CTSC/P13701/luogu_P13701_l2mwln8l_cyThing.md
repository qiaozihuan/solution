upd.2026.11.18 代码第 146 行 `cout<<kk` 写成 `cout<<i` 了。

---

题意可以先理解为找两组解满足丢番图方程 $\sum\limits^{n}_{i=1}{a_ix_i} = m$，两组解重新排列满足对于任意的 $1 \le k_1 < n,1 \le k_2 < n,\sum\limits^{k_1}_{i=1}{x_{1,i}} \not= \sum\limits^{k_2}_{i=1}{x_{2,i}}$。先使用裴蜀定理判定方程有无解，存在解即 $\gcd\limits^{n}_{i=1}{a_i} | m$。

---

首先可以考虑背包 dp，$f_i=1$ 表示对于方程 $\sum\limits^{n}_{i=1}{a_ix_i} = m$ 存在非负整数解，发现只有可行性判断，使用 bitset 优化，时间复杂度应为 $O(\dfrac{nm}{w})$。这部分代码为

```cpp
for(int i=1;i<=n;i++) f[a[i]]=1;
for(int i=1;i*2<=n;i++){
    if(!f[i]) continue;
    f|=f<<i;
}
```

当 $a_i$ 很小时复杂度直接爆炸，但跑同余最短路非常快，令 $k=\min\limits^{n}_{i=1}{a_i}$，时间复杂度为 $O(nk \log k)$，空间复杂度 $O(nk)$。当 $nk \le 5 \times 10^7$ 时跑同余最短路，实际效率 1s；否则跑 dp，实际效率 4s。（不过测试点好像都没卡满，只用了 1.4s）。注意可以先对 $a_i$ 去重，再去掉 $a_i > m$ 的 $a_i$，减小常数。

---

现在已经求出了 f，考虑构造方案：

1. 存在 $a_i=m$，直接输出答案。
2. 从大往小枚举 $a_i$，当 $f_{m-a_i}=1$ 时说明存在一组解，继续找 $m=m-a_i$，重复这样的过程，保证能够找到一组解。这种方式找到的一组解为降序记为 $\{b_i\}$，反转后为升序，记为 $\{b'_i\}$，两组解自动满足对任意的 $1 \le k_1 < n,1 \le k_2 < n,\sum\limits^{k_1}_{i=1}{b_i} \not= \sum\limits^{k_2}_{i=1}{b'_i}$。因为从始至终都从最大的数枚举，若存在 $\sum\limits^{k_1}_{i=1}{b_i}=\sum\limits^{k_2}_{i=1}{b'_i}$，则 $\sum\limits^{k_2}_{i=1}{b'_i}$ 这段前缀可以用更大的数 $\sum\limits^{k_1}_{i=1}{b_i}$ 代替，与从大往小枚举 $a_i$ 矛盾。**仅有一种例外：${b_i}$ 中全是同一个数**，这时候转入第 3 种情况；否则升序输出答案后，再倒序输出一遍即可。
3. 当第 2 种情况中 ${b_i}$ 全是同一个数时，只能重新寻找一组解，从 $a_{i-1}$ 往小的枚举，这组解记为 $\{c_i\}$，要证明 $1 \le k_1 < n,1 \le k_2 < n,\sum\limits^{k_1}_{i=1}{b_i} \not= \sum\limits^{k_2}_{i=1}{c_i}$。得到的 $\{c_i\}$ 显然也是降序的，当 $\{c_i\}$ 不是同一个数时，$c_1 \not | \; m$，则 $c_1 \not | \; b_1$；由于 $b_1 | m$，若 $b_1 | \sum\limits^{k_2}_{i=1}{c_i}$，因为尽可能多选择 $c_1$，则 $\sum\limits^{k_2}_{i=1}{c_i} | m$，但将多个前缀为 $k_2$ 的序列拼接在一起违反了 $\{c_i\}$ 降序，得证；否则当 $\{c_i\}$ 为同一个数时，再分成两种情况讨论。
4. 当 $\operatorname{lcm}(b_1,c_1) \ge m$ 时，可以直接输出答案；
5. 当 $\operatorname{lcm}(b_1,c_1) < m$ 时，每 $ \dfrac{\operatorname{lcm}(b_1,c_1)}{c_1}$ 个 $c_1$ 替换成 $\dfrac{\operatorname{lcm}(b_1,c_1)}{b_1}$ 个 $b_1$，仅保留一组 $ \dfrac{\operatorname{lcm}(b_1,c_1)}{c_1}$ 个 $c_1$。将同时包含 $b_1,c_1$ 的序列升序排序，将最前面的一个 $c_1$ 移动至最后，完成错位，直接输出答案即可。

这部分的时间复杂度可实现为 $O(m)$。

---

代码不太可读

::::info[code]

```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
using namespace std;
const int N=3e5+5,M=1e8+5;
int n,m,a[N],hd[N],ver[M],nxt[M],edge[M],tot;
bitset<N> f;
vector<int> opt;
ll d[N];
priority_queue<pii> q;
bool vis[N];
inline void add(int x,int y,int z){
	ver[++tot]=y,edge[tot]=z,nxt[tot]=hd[x],hd[x]=tot;
}
int main(){
	ios::sync_with_stdio(0); cin.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	sort(a+1,a+n+1);
	n=unique(a+1,a+n+1)-a-1;
	while(a[n]>m&&n) n--;
	if(!n){
		cout<<"impossible";
		return 0;
	}
	int gg=a[1];
	for(int i=2;i<=n;i++) gg=__gcd(gg,a[i]);
	if(m%gg){
		cout<<"impossible";
		return 0;
	}
	if(1ll*a[1]*n<=1e8){
		for(int i=0;i<a[1];i++)
			for(int j=2;j<=n;j++)
				if(a[j]%a[1]) add(i,(i+a[j])%a[1],a[j]);
		memset(d,0x3f,sizeof d);
		d[0]=0;
		q.push({0,0});
		while(!q.empty()){
			int x=q.top().second; q.pop();
			if(vis[x]) continue;
			vis[x]=1;
			for(int i=hd[x];i;i=nxt[i]){
				int y=ver[i],z=edge[i];
				if(d[y]>d[x]+z){
					d[y]=d[x]+z;
					q.push({-d[y],y});
				}
			}
		}
		for(int i=0;i<a[1];i++)
			if(d[i]<=m){
				for(int j=d[i];j<=m;j+=a[1]){
					if(f[j]) break;
					f[j]=1;
				}
			}
	}
	else{
		f[0]=1;
        for(int i=1;i<=n;i++) f[a[i]]=1;
        for(int i=1;i*2<=n;i++){
            if(!f[i]) continue;
            f|=f<<i;
        }
	}
	bool flag=0;
	for(int i=n;i;i--){
		if(!f[m-a[i]]) continue;
		flag=1;
		int j=i,r=m;
		while(r){
			while(j&&(r-a[j]<0||(r-a[j]>=0&&!f[r-a[j]]))) j--;
			opt.push_back(a[j]);
			r-=a[j];
		}
		break;
	}
	if(!flag){
		cout<<"impossible";
		return 0;
	}
	if(opt.size()==1){
		cout<<"possible\n1\n"<<m<<"\n1\n"<<m;
		return 0;
	}
	flag=0;
	for(int i=1;i<(int)opt.size();i++)
		if(opt[i]!=opt[i-1]){
			flag=1;
			break;
		}
	if(flag){
		cout<<"possible\n";
		cout<<opt.size()<<'\n';
		for(auto i:opt) cout<<i<<' ';
		reverse(opt.begin(),opt.end());
		cout<<'\n'<<opt.size()<<'\n';
		for(auto i:opt) cout<<i<<' ';
	}
	else{
		int v=lower_bound(a+1,a+n+1,opt[0])-a-1,kk=opt[0];
		flag=0;
		opt.clear();
		for(int i=v;i;i--){
			if(!f[m-a[i]]) continue;
			flag=1;
			int j=i,r=m;
			while(r){
				while(j&&(r-a[j]<0||(r-a[j]>=0&&!f[r-a[j]]))) j--;
				opt.push_back(a[j]);
				r-=a[j];
			}
			break;
		}
		if(!flag){
			cout<<"impossible";
			return 0;
		}
		flag=0;
		for(int i=1;i<(int)opt.size();i++)
			if(opt[i]!=opt[i-1]){
				flag=1;
				break;
			}
		if(!flag){
			long long lcm=1ll*kk/__gcd(kk,opt[0])*opt[0];
			cout<<"possible\n"<<m/kk<<'\n';
			for(int i=kk;i<=m;i+=kk) cout<<kk<<' ';
			if(lcm>=m){
				cout<<'\n'<<opt.size()<<'\n';
				for(int i=opt[0];i<=m;i+=opt[0]) cout<<opt[0]<<' ';
			}
			else{
				int rr=opt[0];
				opt.clear();
				opt.push_back(rr);
				for(int i=rr+lcm;i<=m;i+=lcm)for(int j=1;j<=lcm/kk;j++)opt.push_back(kk);
				for(int i=(m-rr)/lcm*lcm+rr*2;i<=m;i+=rr) opt.push_back(rr);
				cout<<'\n'<<opt.size()<<'\n';
				for(auto i:opt) cout<<i<<' ';
			}
		}
		else{
			cout<<"possible\n"<<m/kk<<'\n';
			for(int i=kk;i<=m;i+=kk) cout<<kk<<' ';
			cout<<'\n'<<opt.size()<<'\n';
			for(auto i:opt) cout<<i<<' ';
		}
	}
	return 0;
}
```

::::
