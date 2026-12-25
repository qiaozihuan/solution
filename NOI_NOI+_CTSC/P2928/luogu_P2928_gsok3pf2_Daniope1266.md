数学题。

由初中物理就教过的**相对运动**可知，每个杀手的移动速度相对 Bessie 为 $\overrightarrow{V_S}-\overrightarrow{V_B}$，在此题中就是 $(v_x-bv_x,v_y-bv_y)$.

然后以 Bessie 出发点为原点建系，那么每个杀手坐标就是 $(x_i-bx_i,y_i-by_i)$.

然后判断杀手的运动轨迹是否与半径为 $R$ 圆心在坐标原点的圆相交即可。

### 近视后人：尽量不要用 $y=kx+b$，有一堆 corner case .

对于 $y=kx+b$ 的式子：

这两个方程：$x^2+y^2=t^2,y=kx+b$.

$$x^2+(kx+b)^2=t^2$$

$$(k^2+1)x^2+(2kb)x+b^2=t^2$$

$$(k^2+1)x^2+(2kb)x+(b^2-t^2)=0$$

$$\Delta = 4(k^2b^2-(k^2+1)(b^2-t^2))$$

$$x=\displaystyle \frac{(-2kb)\pm \sqrt\Delta}{2k^2+2}$$

从 $x,y$ 出发的速度为 $v_x,v_y$ 的轨迹转化成 $y=kx+b$.

$y$ 通过 $(x,y)$ 和 $(x+v_x,y+v_y)$.

$$k=\displaystyle \frac{v_y}{v_x}$$

$$b=y-kx$$

解出解以后按时间塞入优先队列然后用类似扫描线的方式扫一遍就行

### 注意特判以下几种情况：

- $v_x=0$ 即 $k=\infty$.
- 起点在圆内。
- 插入优先队列的时间反了。
- 相同时间进 / 出先插入进的。
- 小心 `inf` 和 `nan`.
- 如果一个 `double` 类型的 $x$ **都不**满足 $x>0,x<0,x=0$，那么它是 `nan`.

:::warning[屎山代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define dbg(x) cerr << "[" << #x << "] = "<<x<<endl;
#define endl "\n"
#define ED cout<<endl;
#define cr(x) cout<<(x)<<endl;
#define cr2(x,y) cout<<(x)<<" "<<(y)<<endl;
#define cr3(x,y,z) cout<<(x)<<" "<<(y)<<" "<<(z)<<endl;
#define cr4(x,y,z,w) cout<<(x)<<" "<<(y)<<" "<<(z)<<" "<<(w)<<endl;
#define cr5(x,y,z,w,r) cout<<(x)<<" "<<(y)<<" "<<(z)<<" "<<(w)<<" "<<(r)<<endl;
#define INF 1000000000000000009ll
#define fi first
#define se second
#define d double
const d eps=1e-6;
d rr;
int n;
d bx,by,bvx,bvy;
struct ss{
	d x,y;
	d vx,vy;
};
ss ki;
struct xd{
	d k,b;
};
bool isnn(d a){
	return !((a>0)||(a<0)||(a==0));
}
#define ppp pair<d,d>
bool big(d ak,d b) { //a >= b?
	return ((ak-b)>-eps);
}
ppp jhr(xd ak){
	if(ak.k>=INF-10){
//		cr3("ak",ak.k,ak.b)
		ppp ans;
		ans.fi=sqrt(rr*rr-ak.b*ak.b);
		ans.se=-sqrt(rr*rr-ak.b*ak.b);
//		cr3("aji",ans.fi,ans.se)
		return ans;
	}
	d k=ak.k,b=ak.b;
	d del=4.0*(k*k*b*b-(k*k+1)*(b*b-rr*rr));
//	cr4("ppp",k,b,del)
	ppp ans;
	ans.fi=(sqrt(del)-2*k*b)/(2*k*k+2);
	ans.se=(-sqrt(del)-2*k*b)/(2*k*k+2);
	if(big(ans.fi,ans.se))swap(ans.fi,ans.se);
//	cr3("TX",ans.fi,ans.se)
	return ans;
}  
d _abs(d ak) {
	return ak>eps?ak:-ak;
}
xd zz(ss ak){
	xd al;
	if(ak.vx==0)al.k=INF,al.b=ak.x;
	else al.k=(ak.vy)/(ak.vx),al.b=ak.y-ak.x*al.k;
//	cr3("zz",al.k,al.b)
	return al;
}
priority_queue<pair<d,int>,vector<pair<d,int> >,greater<pair<d,int> > > q;
bool is(d ak,d b) { //a = b?
	return (_abs(ak-b)<=eps);
}
void pnt(d nn){
	cout<<fixed<<setprecision(10)<<nn<<endl;
}
void h0peakioi() {
	cin>>n>>rr>>bx>>by>>bvx>>bvy;
	for(int i=1;i<=n;i++){
		cin>>ki.x>>ki.y>>ki.vx>>ki.vy;
		ki.x-=bx,ki.y-=by,ki.vx-=bvx,ki.vy-=bvy;
		ppp ans=jhr(zz(ki));
		
		d tm1=(ans.fi-ki.x)/ki.vx;
		d tm2=(ans.se-ki.x)/ki.vx;
		
		if(ki.vx==0){
			tm1=(ans.fi-ki.y)/ki.vy;
			tm2=(ans.se-ki.y)/ki.vy;
		}
		if(tm2<tm1&&!isnn(tm1)&&!isnn(tm2))swap(tm1,tm2);
        else if(tm2<tm1){
            if(isnn(tm1))tm1=tm2;
            dbg(tm1);
        }
//        cr3("tx",tm1,tm2)
		if(big(0,tm1))tm1=0;
		if(big(0,tm2)||isnn(tm2)||isnn(tm1)){continue;}
		q.push({tm1,-1});
		q.push({tm2,1});
//		 cr3("ps",tm1,tm2)
	}
	int ans=0,now=0;
	while(!q.empty()){
		auto u=q.top();
//		 cr3("LLL",u.fi,u.se)
		q.pop();
		now-=u.se;
		ans=max(ans,now);
	}
	cr(ans)
}
signed main() {
	// freopen("stone.in", "r", stdin);
	// freopen("stone.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	int ToT = 1;
//	cin>>ToT;
	while (ToT--) {
		h0peakioi();
	}
}
```
:::
