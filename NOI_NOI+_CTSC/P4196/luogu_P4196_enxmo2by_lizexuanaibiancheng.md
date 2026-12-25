其实半平面交的情况有很多种：

1. 空集
2. 一个点
3. 一条线段
4. 一条射线
5. 一条直线
6. 封闭的凸多边形
7. 开放凸多边形连续的一部分（比如一个角）
8. 两条平行线之间的部分
9. 整个平面

先把所有直线按极角排序。定义第 $i$ 条直线为 $l_i$，极角为 $a_{i}$。令 $l_{n+1} = l_{1},a_{n+1} = a_{1}+2\pi$。统计相邻两条直线之间的角度取 $(0..2\pi]$ 的值，有多少个角度 $\ge \pi$：

+ 有两处：必然只有平行反向的两条，两处差均 $ = \pi$，对应情况 1. 5. 8.

+ 有一处：差 $\ge \pi$ 的位置必然无法“封口”，对应情况 1. 4. 7.

+ 有零处：不出现相邻两条直线极角差超过 $\pi$ 的情况，对应情况 1. 2. 3. 6.

+ 没有直线：对应情况 1.

因为题目的特殊性质，这样的情况只有零处，只考虑情况 1. 2. 3. 6.

考虑把所有直线加入栈中，判断直线要不要。

（以下红线为栈顶的后一个，黄线为栈顶，蓝线为新加入的直线，粉色部分表示半平面交的答案，看黄线是否会被删掉）

![](https://cdn.luogu.com.cn/upload/image_hosting/y47an6tq.png)

红线与黄线的交点在蓝线左侧，所以不删。

![](https://cdn.luogu.com.cn/upload/image_hosting/l6ked877.png)

红线与黄线的交点在蓝线右侧，所以把黄线删了。

通过这个简单的算法后，会有一个问题产生：最后答案的首尾有可能会不满足以上算法。就像这样：（红线为答案的第一项，蓝线为最后一项）

![](https://cdn.luogu.com.cn/upload/image_hosting/s3gguit9.png)

定义答案数组为 $p$，当前答案的第一项为 $l$，最后一项为 $r$，那么只会有 $p_{r} \to p_{l} \to p_{l+1}$ 或 $p_{r-1} \to p_{r} \to p_{l}$ 不满足上面的算法，弹掉即可。因为不止弹一次，所以走指针。

因为题目的特殊性质，算法到这里就完了。但是如果是求半平面交，就还有还需要在上面的算法考虑：**任何一步出现答案序列中相邻直线极角差 $\ge \pi$ 则说明交集是空集**。这很重要。为什么？因为当前考虑的是初始直线相邻两项的角度（取 $(0..2\pi]$ 的值）均 $< \pi$，当发生这种情况，说明弹到只留了一条直线（一条直线弹不了），新加入直线就一定交出了空集。因此“原本极角差应该 $< \pi$ 的位置出现了极角差 $\ge \pi$”可以作为判交集为空集的条件。（可以自行画图分析）

code:
```cpp
#include<bits/stdc++.h>
#define ld long double
#define int long long
using namespace std;
const int N = 2010;
const ld eps = 1e-12,PI = acos((ld)-1.0),INF = 1e18;
inline bool zero(ld x){
	return fabs(x) <= eps;
}struct Vector{
	ld x,y;
}point[N];
inline bool operator == (const Vector &a,const Vector &b){          // 相等
	return (zero(a.x-b.x) && zero(a.y-b.y));
}inline Vector operator + (const Vector &a,const Vector &b){        // 向量加
	return (Vector){a.x+b.x,a.y+b.y};
}inline Vector operator - (const Vector &a){                        // 取反
	return (Vector){-a.x,-a.y};
}inline Vector operator - (const Vector &a,const Vector &b){        // 向量减
	return a+(-b);
}inline ld dot(const Vector &a,const Vector &b){                    // 点乘
	return a.x*b.x+a.y*b.y;
}inline ld cross(const Vector &a,const Vector &b){                  // 叉乘
	return a.x*b.y-a.y*b.x;
}inline ld sqr(const Vector &a){                                    // 模长
	return sqrt(dot(a,a));
}inline Vector operator * (const Vector &a,const ld &b){            // 向量实数乘
	return (Vector){a.x*b,a.y*b};
}inline Vector operator * (const ld &a,const Vector &b){            // 同上
	return b*a;
}inline Vector operator * (const Vector &a,const Vector &b){        // 向量复数乘
	return (Vector){a.x*b.x-a.y*b.y,a.x*b.y+a.y*b.x};
}inline Vector operator / (const Vector &a,const ld &b){            // 向量实数除
	return (Vector){a.x/b,a.y/b};
}inline Vector operator / (const Vector &a,const Vector &b){        // 向量复数除
	return (Vector){a.x*b.x+a.y*b.y,-(a.x*b.y-a.y*b.x)}/sqr(b);
}inline Vector conj(const Vector &a){                               // 共轭
	return (Vector){a.x,-a.y};
}inline Vector norm(const Vector &a){                               // 模长归为一
	return a/sqr(a);
}inline ld arg(const Vector &a){                                    // 辐角（与x轴的角度）
	ld t = atan2(a.y,a.x);
	if(t < -PI+eps) return t+2*PI;
	else return t;
}struct Line{
	Vector p,v;
}tmp[N],line[N];
inline Vector q(const Line &a){                                     // 求直线上另一点
	return a.p+a.v;
}inline ld pos(const Line &a,const Vector &b){                      // 判断方向
	return cross(a.v,b-a.p);
}inline Vector inter(const Line &a,const Line &b){                  // 求直线的交点
	if(zero(cross(a.v,b.v))){
		return (Vector){INF,INF};
	}ld w1 = pos(a,b.p),w2 = -pos(a,q(b));
	return (w1*q(b) + w2*b.p) / (w1+w2);
};
ld angle[N];
int n,m,tot,sta[N];
signed main(){
	ios_base::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin >> n;
	int cut = 0,cnt = 0;
	for(int i = 1;i <= n;++i){
		Vector las,first,k;
		cin >> m >> first.x >> first.y;
		las = first;
		for(int j = 2;j <= m;++j){
			cin >> k.x >> k.y;
			tmp[++cnt] = (Line){las,k-las};
			las = k;
		}tmp[++cnt] = (Line){las,first-las};
	}
	sort(tmp+1,tmp+1+cnt,[&](Line &a,Line &b){
		if(zero(arg(a.v)-arg(b.v))) return pos(a,b.p) < -eps;
		else return arg(a.v) < arg(b.v);
	});//相同极角，优先获得其它直线左边的
	for(int i = 1;i <= cnt;++i){
		if(cut == 0 || arg(line[cut].v) < arg(tmp[i].v)-eps) line[++cut] = tmp[i],angle[cut] = arg(line[cut].v);
	}line[cut+1] = line[1];angle[cut+1] = angle[1]+2*PI;
	int cutS = 0;
	for(int i = 1;i <= cut;++i){
		ld w = angle[i+1]-angle[i];
		while(w <= 0) w += 2*PI;
		while(w > 2*PI) w -= 2*PI;
		cutS += (w >= PI);
	}
	if(cutS >= 1){      // 删了也能过
		cout << "0.000\n";
		return 0;
	}
	for(int i = 1;i <= cut;++i){
		while(tot >= 2 && pos(line[i],point[tot]) < -eps) tot--;
		sta[++tot] = i;point[tot] = inter(line[sta[tot-1]],line[sta[tot]]);
	}
	int l = 1,r = tot;
	while(r-l > 1){
		if(pos(line[sta[l]],point[r]) < -eps) r--;
		else if(pos(line[sta[r]],point[l+1]) < -eps) l++;
		else break;
	}point[l] = inter(line[sta[l]],line[sta[r]]);
	for(int i = l;i <= r;++i) angle[i] = arg(line[sta[i]].v);
	point[r+1] = point[l],angle[r+1] = angle[l]+2*PI;
	ld S = 0;
	cutS = 0; 
	for(int i = l;i <= r;++i){
		ld w = angle[i+1]-angle[i];
		while(w <= 0) w += 2*PI;
		while(w > 2*PI) w -= 2*PI;
		cutS += (w >= PI);
		S += cross(point[i],point[i+1]);
	}
	if(cutS >= 1){     // 删了也能过
		cout << "0.000\n";
		return 0;
	}
	cout << fixed << setprecision(3) << S*0.5L << "\n";
	return 0;
}
```
