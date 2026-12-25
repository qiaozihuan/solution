提供一种和目前题解完全不同的做法。  

注意到 $n$ 和 $q$ 并不大，考虑根号重构。我们每 $b$ 次操作分成一块，每个块内维护 $4$ 种操作。以下所有操作均在块内进行。

首先，我们在每个块内只会发生 $b$ 次修改 $c$ 的操作，所以可以先把 $c$ 发生修改的位置看成完全不同的颜色，dfs 求出所有 $c$ 相同的四连通块。

发生修改的连通块只有 $O(b) $ 个，将这些连通块与其直接四连通的连通块称为关键的，只有关键连通块会相互连接，可以对其建图，这样我们每个实际的连通块在转化后只有 $O(b)$ 个点。总复杂度 $nmq/b$

此时，对于 $1$ 操作，可以直接修改， $2$，$3$ 操作可以在建出的图上dfs出每个需要的连通块算答案，对整个连通块修改，只需要考虑第 $4$ 个操作就行。前三个操作总复杂度 $O(qb)$  

注意到每个 $2$ 操作如果是非关键连通块，只会修改一个连通块，否则只会修改关键连通块。所以 $a$ 发生变化的非关键、关键连通块数都只会有 $O(b)$ 个，我们每次 $4$ 操作中，不变量部分预处理，可以直接枚举发生过变化的 $O(b)$ 个连通块，计算变化量的贡献即可。复杂度 $O(qb)$

但以上需要 $O(1)$ 找到每个连通块对一次询问的贡献，也就是需要 $O(1)$ 计算每个连通块 $x \leq r$ 和 $x < l$ 的点数，由于询问只有 $O(b)$ 个，这样的 $l-1$ 和 $r$ 只有 $O(b)$ 个，对其进行离散化。

预处理每个变化的连通块中关于每个 $lim$ 的 $x \leq lim$ 的答案，离散化后两维都是 $O(b)$ 的，可以用 $O(nmq/b+qb)$ 做到，就做完了一个块。到下一个块时每个 $a$ 加上本次该连通块的变化量，就做完了。  

总复杂度 $O(qb+nmq/b)$。$b$ 取 $\sqrt {nm}$ 时复杂度为 $O(q\sqrt {nm})$。由于常数问题我代码中取 $b=5000$ 时较快。实际不可能所有部分同时卡到 $b$，常数不大，但还是非常卡常。

:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
unsigned int n,m,q,c[150005][11],flag[150005][11],f[2000005],siz[2000005],lst[2000005];
int tmpx[2000005],tmpy[2000005];
inline int check(int a,int b){
	return c[tmpx[a]][tmpy[a]] == c[tmpx[b]][tmpy[b]];
}
unsigned int sum[150005],a[150005][11],tmpv[2000005],sum2[2000005];
bool vis[2000005];
int tmpq,vis2[2000005];
unsigned int summ[5005][10000],flagg[2000005],flag2[2000005];
int li[150005],cntl,cntt;
pair<int,int> bian[2000005];
int b[2000005],sumd[2000005],cnt2;
unsigned int op[10005],xx[10005],yy[10005],z[10005];
unsigned int tmpa;
inline void dfs(int x,unsigned int v){
	if(vis2[x] == tmpq){
		return;
	}
	vis2[x] = tmpq;
//	cerr << x << "   ";
	tmpv[x] += v;
	tmpa += siz[x];
	for(int i2 = sumd[x];i2 < sumd[x + 1];i2++){
		int i = b[i2];
		if(check(x,i)){
			dfs(i,v);
		}
	}
}
inline void dfss(int x){
	if(vis[x]){
		return;
	}
	vis[x] = 1;
	for(int i2 = sumd[x];i2 < sumd[x + 1];i2++){
		int i = b[i2];
		dfss(i);
	}
}
inline unsigned int dfs2(int x){
	if(vis2[x] == tmpq){
		return 0;
	}
	vis2[x] = tmpq;
	unsigned int ans = sum2[x] + siz[x] * tmpv[x];
//	cout << x << "   " << sum2[x] + siz[x] * tmpv[x] << '\n';
	for(int i2 = sumd[x];i2 < sumd[x + 1];i2++){
		int i = b[i2];
		if(check(x,i)){
			ans += dfs2(i);
		}
	}
	return ans;
}
unsigned int now[10000005][2],cnt3;
inline char gc(){
	static char buf[1000005],*p1 = buf,*p2 = buf;
	return (p1 == p2 && (p2 = (p1 = buf) + fread(buf,1,100000,stdin),p1 == p2) ? EOF : *p1++);
}
inline void read(unsigned int &x){
	char ch = gc();
	x = 0;
	while(!isdigit(ch)){
		ch = gc();
	}
	while(isdigit(ch)){
		x = (x << 3) + (x << 1) + ch - '0';
		ch = gc();
	}
}
inline void write(unsigned int x){
	if(x > 9){
		write(x / 10);
	}
	putchar('0' + x % 10);
}
int flagc[10000005];
int main(){
//	freopen("114.in","r",stdin);
//	freopen("a.out","w",stdout);
	cin >> n >> m >> q;
	for(int i = 1;i <= n;i++){
		for(int j = 1;j <= m;j++){
			read(c[i][j]);
		}
	}
	unsigned int bb = 5000;
	while(q){
		int cnt = min(q,bb);
		cntl = 0;
		cnt2 = 0;
		for(int i = 1;i <= cnt;i++){
			read(op[i]);
			read(xx[i]);
			read(yy[i]);
			if(op[i] <= 2){
				read(z[i]);
			}
			if(op[i] == 1){
				if(!flag[xx[i]][yy[i]]){
					flagc[1000000 + i] = c[xx[i]][yy[i]];
					c[xx[i]][yy[i]] = 1000000 + i;
				}
				flag[xx[i]][yy[i]] = 1;
			}
			if(op[i] == 4){
				li[++cntl] = xx[i] - 1;
				li[++cntl] = yy[i];
			}
		}
		sort(li + 1,li + cntl + 1);
		cntl = unique(li + 1,li + cntl + 1) - li - 1;
		tmpq++;
		int cntf = 0;
		for(unsigned int i = 1;i <= n;i++){
			sum[i] = sum[i - 1];
			for(unsigned int j = 1;j <= m;j++){
				int ff = i * m + j;
				if(vis2[ff] != tmpq){
					vis2[ff] = tmpq;
					cntf++;
					tmpx[cntf] = i;
					tmpy[cntf] = j;
					tmpv[cntf] = vis[cntf] = 0;
					siz[cntf] = sum2[cntf] = 0;
					lst[cntf] = 0;
					cnt3 = 1;
					now[cnt3][0] = i;
					now[cnt3][1] = j;
					while(cnt3){
						unsigned int x2 = now[cnt3][0];
						unsigned int y2 = now[cnt3--][1];
						unsigned int x = x2 * m + y2;
//						cout << "...........";
						f[x] = cntf;
						siz[cntf]++;
						sum2[cntf] += a[x2][y2];
						if(x2 > 1 && c[x2 - 1][y2] == c[x2][y2] && vis2[x - m] != tmpq){
							now[++cnt3][0] = x2 - 1;
							now[cnt3][1] = y2;
							vis2[x - m] = tmpq;
						}
						if(x2 < n && c[x2 + 1][y2] == c[x2][y2] && vis2[x + m] != tmpq){
							now[++cnt3][0] = x2 + 1;
							now[cnt3][1] = y2;
							vis2[x + m] = tmpq;
						}
						if(y2 > 1 && c[x2][y2 - 1] == c[x2][y2] && vis2[x - 1] != tmpq){
							now[++cnt3][0] = x2;
							now[cnt3][1] = y2 - 1;
							vis2[x - 1] = tmpq;
						}
						if(y2 < m && c[x2][y2 + 1] == c[x2][y2] && vis2[x + 1] != tmpq){
							now[++cnt3][0] = x2;
							now[cnt3][1] = y2 + 1;
							vis2[x + 1] = tmpq;
						}
					}
				}
				sum[i] += a[i][j];
//				cout << f[i * m + j] << " ";
			}
//			cout << '\n';
		}
//		cout << '\n';
		for(int i = 1;i <= cnt;i++){
			if(op[i] == 1){
				if(flag[xx[i]][yy[i]] == 1){
					c[xx[i]][yy[i]] = flagc[1000000 + i];
				}
				flag[xx[i]][yy[i]] = 2;
			}
		}
		for(int i = 1;i <= cntf;i++){
			sumd[i] = 0;
		}
		for(int i = 1;i <= n;i++){
			for(int j = 1;j <= m;j++){
				if(flag[i][j]){
					if(i > 1){
						sumd[f[i * m + j]]++;
						sumd[f[i * m + j - m]]++;
						bian[++cnt2] = {f[i * m + j],f[i * m + j - m]};
					}
					if(j > 1){
						sumd[f[i * m + j]]++;
						sumd[f[i * m + j - 1]]++;
						bian[++cnt2] = {f[i * m + j],f[i * m + j - 1]};
					}
					if(i < n && !flag[i + 1][j]){
						sumd[f[i * m + j]]++;
						sumd[f[i * m + j + m]]++;
						bian[++cnt2] = {f[i * m + j],f[i * m + j + m]};
					}
					if(j < m && !flag[i][j + 1]){
						sumd[f[i * m + j]]++;
						sumd[f[i * m + j + 1]]++;
						bian[++cnt2] = {f[i * m + j],f[i * m + j + 1]};
					}
					flag[i][j] = 0;
				}
			}
		}
		sort(bian + 1,bian + cnt2 + 1);
		for(int i = 1;i < cnt2;i++){
			if(bian[i] == bian[i + 1]){
				sumd[bian[i].first]--;
				sumd[bian[i].second]--;
			}
		}
////		cerr << cnt2 << '\n';
		sumd[0] = 1;
		for(int i = 1;i <= cntf + 1;i++){
			sumd[i] += sumd[i - 1];
		}
        assert(sumd[cntf + 1] <= 2000000);
		for(int i = 1;i <= cnt2;i++){
			if(i == cnt2 || bian[i] != bian[i + 1]){
				b[--sumd[bian[i].first]] = bian[i].second;
				b[--sumd[bian[i].second]] = bian[i].first;
			}
		}
		cntt = 0;
		for(int i = 1;i <= cnt;i++){
			if(op[i] == 2){
				dfss(f[xx[i] * m + yy[i]]);
			}
		}
		for(int i = 1;i <= cntf;i++){
			if(vis[i]){
				cntt++;
				flagg[i] = cntt;
				flag2[cntt] = i;
//				cout << i << "...\n";
			}
		}
		int tmpi = 1;
		for(int i = 1;i <= n;i++){
			while(tmpi <= cntl && i > li[tmpi]){
				tmpi++;
			}
			for(int j = 1;j <= m;j++){
				if(vis[f[i * m + j]]){
					if(!lst[flagg[f[i * m + j]]]){
						lst[flagg[f[i * m + j]]] = tmpi;
					}
					summ[tmpi][flagg[f[i * m + j]]]++;
				}
			}
		}
		for(int i = 1;i <= cntt;i++){
			for(int j = lst[i];j <= cntl;j++){
				summ[j][i] += summ[j - 1][i];
//				cout << li[j] << " " << i << "   " << summ[j][i] << '\n';
			}
		}
		for(int i = 1;i <= cnt;i++){
			tmpq++;
			if(op[i] == 1){
				c[xx[i]][yy[i]] = z[i];
			}else if(op[i] == 2){
				tmpa = 0;
				dfs(f[xx[i] * m + yy[i]],z[i]);
			}else if(op[i] == 3){
				write(dfs2(f[xx[i] * m + yy[i]]));
				putchar('\n');
			}else{
				unsigned int ans = (sum[yy[i]] - sum[xx[i] - 1]);
				int x2 = lower_bound(li + 1,li + cntl + 1,xx[i] - 1) - li;
				int y2 = lower_bound(li + 1,li + cntl + 1,yy[i]) - li;
//				cout << ans << "    ";
				for(int j = 1;j <= cntt;j++){
//					cout << tmpv[flag2[j]] << "   " << summ[y2][j] << " ";
//					cout << summ[x2][j] << '\n';
					ans += tmpv[flag2[j]] * (summ[y2][j] - summ[x2][j]);
				}
				write(ans);
				putchar('\n');
			}
		}
		for(int i = 1;i <= n;i++){
			for(int j = 1;j <= m;j++){
				a[i][j] += tmpv[f[i * m + j]];
			}
		}
		for(int i = 1;i <= cntt;i++){
			for(int j = lst[i];j <= cntl + 1;j++){
				summ[j][i] = 0;
			}
		}
        assert(cntt <= 10000 && cntl <= 5000);
		q -= cnt;
		for(int i = 1;i <= cntf;i++){
			sumd[i] = 0;
		}
	}
	return 0;
}
/*
*/
```

:::
