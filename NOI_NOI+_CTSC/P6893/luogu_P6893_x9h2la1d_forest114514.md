### P6893 [ICPC2014 WF] Buffed Buffet

二合一好题，~~都二合一了还好题~~。

首先离散食物只能背包，设 $f_{i}$ 表示吃了 $i$ 重量食物的最大收益。

转移显然是 $f^{'}_{i}=\max \limits_{jw\leq i}f_{i-jw}+jt_0-\frac{1}{2}j(j-1)\Delta t$，显然权值函数 $w(j)=jt_0-\frac{1}{2}j(j-1)\Delta t$ 是凸的，有决策单调性，可以直接按余数分类做到 $O(nW\log W)$，相似的题 **LOJ6039. 「雅礼集训 2017 Day5」珠宝** 也是权值贪心后是凸的，也能决策单调性分治。

然后连续食物这玩意和可分割的背包一样，所以直接贪心，但是考虑怎么处理两个东西当前收益相等，重量和变化量不同的情况。在微小的时刻显然可以看做同时吃了两个物品使得产生了相同的收益变化量，即吃完后还是当前顺时收益相等。

比如 $(t_0,\Delta t),(t_0,\Delta T)$ 显然有 $t_0-a\Delta t=t_0-b\Delta T\to a=x_0\Delta T,b=x_0\Delta t$ 此时吃了 $a+b=x_0(\Delta T+\Delta t)$ 的食物，变化了 $x_{0} \Delta T\Delta t$ 的美味度，所以变成了一个 $(t_0,\frac{\Delta T\Delta t}{\Delta T+\Delta t})$ 的新物品。

对每个整数重量算出连续食物的贡献，最后做一个 $O(W)$ 合并即可。

时间复杂度 $O(nW\log W)$，瓶颈在第一部分的 DP。

代码：

```cpp
#define int LL
#define pii pair<db,db>
#define double db
const int N=255,M=1e4+100;
int n,W;
int w,t0,dt;
int f[M],g[M];
int calc(int j){
	return j*t0-j*(j-1)*dt/2;
}
void solve(int l,int r,int L,int R,int C){
	if(l>r) return;
	int mid=l+r>>1,p=L;
	rep(i,L,min(R,mid)) if(f[C+mid*w]<g[C+i*w]+calc(mid-i)&&g[C+i*w]!=-INF) f[C+mid*w]=g[C+i*w]+calc(mid-i),p=i;
	solve(l,mid-1,L,p,C);
	solve(mid+1,r,p,R,C);
}
pii ele[N];
int tot;
db val[M];
bool _ED;
signed main(){
	fprintf(stderr,"%.20lf MB\n",(&_ST-&_ED)/1048576.0);
	//ios::sync_with_stdio(false);
	//cin.tie(0);cout.tie(0);
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	read(n,W);
	rep(j,1,W) f[j]=-INF,val[j]=-INF;
	f[0]=val[0]=0;
	rep(i,1,n){
		char op=gc();gc();
		if(op=='D'){
			read(w,t0,dt);if(w>W) continue;
			swap(f,g);rep(j,0,W) f[j]=-INF;
			rep(st,0,w-1) solve(0,(W-st)/w,0,(W-st)/w,st);
		}
		else read(t0,dt),ele[++tot]={t0,dt};
	}
	if(!tot&&f[W]==-INF) return puts("impossible"),0;
	sort(ele+1,ele+1+tot,[](pii x,pii y){return x.fi>y.fi;});
	double cur=0,nxt=1,sum=0;
	ele[tot+1]={-INF,-INF};
	rep(i,1,tot){
		double t0=ele[i].fi,dt=ele[i].sc;
		while(nxt<=W&&t0-(nxt-cur)*dt>=ele[i+1].fi){
			double del=(nxt-cur);
			val[(int)nxt]=sum+t0*del-dt*del*del/2;
			sum=val[(int)nxt],cur=nxt,t0-=del*dt,nxt+=1;
		}
		if(i==tot) break;
		double del=(t0-ele[i+1].fi)/dt;
		sum+=t0*del-dt*del*del/2,cur+=del;
		ele[i+1].sc=dt*ele[i+1].sc/(dt+ele[i+1].sc);
	}
	db ans=-INF;
	rep(i,0,W) ans=max(ans,val[W-i]+f[i]);
	printf("%.10Lf\n",ans);
	fprintf(stderr,"%.4lf s\n",1.0*clock()/CLOCKS_PER_SEC);
	return 0;
}
```
