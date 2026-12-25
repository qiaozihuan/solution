并不难，纯纯恶心人。所有操作都是仿射变换，不烦设标记 $T=(a,b,c,d,e,f)$ 表示变换 $(x^\prime,y^\prime)=(ax+by+c,dx+ey+f)$

显然其幺元为 $(1,0,0,0,1,0)$。

然后要合并两个标记 $T,T^\prime$（这里假定 $T^\prime$ 是新的标记），把式子展开有：

$$\begin{aligned}T\times T^\prime=\;&(aa^\prime+db^\prime,ba^\prime+eb^\prime,ca^\prime+fb^\prime+c^\prime,\\&ad^\prime+de^\prime,bd^\prime+ee^\prime,cd^\prime+fe^\prime+f^\prime)\end{aligned}$$

为了回答询问，我们需要维护信息 $S=(\sum x,\sum y,\sum x^2,\sum y^2\sum xy,l)$，两个信息合并直接相加即可。

然后要信息和标记合并，同样展开式子得：

$$\begin{aligned}S\times T=\;&(a\sum x+b\sum y+cl,d\sum x+e\sum y+fl,\\&a^2\sum x^2+b^2\sum y^2+c^2l+2ab\sum xy+2ac\sum x+2bc\sum y,\\&d^2\sum x^2+e^2\sum y^2+f^2l+2de\sum xy+2df\sum x+2ef\sum y,\\&ad\sum x^2 +be\sum y^2+(ae+bd)\sum xy+(af+cd)\sum x+(bf+ce)\sum y+cfl)\end{aligned}$$

平移对应变换 $M(a,b)=(1,0,a,0,1,b)$，绕原点旋转对应 $R(\theta)=(\cos \theta,-\sin \theta,0,\sin \theta,\cos\theta,0)$，以原点为中心放缩对应 $Z(\lambda)=(\lambda,0,0,0,\lambda,0)$。

给出的所以操作都可以用上述操作转化掉，对于查询，操作 6 就直接输出 $(\frac{\sum x}{l},\frac{\sum y}{l})$，操作 7 拆开可得 $\sum x^2+\sum y^2+a^2l+b^2l-2a\sum x-2b\sum y$。

复杂度大常数 $O(q\log n)$。

::::info[code]
```cpp
struct Tag {
	f16 a, b, c, d, e, f;
	Tag(f8 a = 1, f8 b = 0, f8 c = 0, f8 d = 0, f8 e = 1, f8 f = 0)
	: a(a), b(b), c(c), d(d), e(e), f(f) {}
	
	Tag operator*(const Tag& t) {
		return Tag(
			a*t.a + d*t.b, b*t.a + e*t.b, c*t.a + f*t.b + t.c,
			a*t.d + d*t.e, b*t.d + e*t.e, c*t.d + f*t.e + t.f
		);
	}
	
	void apply(const Tag& t) { *this = *this * t; }
};

struct Info {
	f8 x, y, x2, y2, xy; int l;
	Info(f8 x = 0, f8 y = 0, f8 x2 = 0, f8 y2 = 0, f8 xy = 0, int l = 0)
	: x(x), y(y), x2(x2), y2(y2), xy(xy), l(l) {}
	
	Info operator*(const Tag& t) {
		return Info(
			t.a*x + t.b*y + t.c*l,
			t.d*x + t.e*y + t.f*l,
			t.a*t.a*x2 + t.b*t.b*y2 + t.c*t.c*l + 2*t.a*t.b*xy + 2*t.a*t.c*x + 2*t.b*t.c*y,
			t.d*t.d*x2 + t.e*t.e*y2 + t.f*t.f*l + 2*t.d*t.e*xy + 2*t.d*t.f*x + 2*t.e*t.f*y,
			t.a*t.d*x2 + t.b*t.e*y2 + (t.a*t.e + t.b*t.d)*xy + (t.a*t.f + t.c*t.d)*x + (t.b*t.f + t.c*t.e)*y + t.c*t.f*l,
			l
		);
	}
	
	void apply(const Tag& t) { *this = *this * t; }
	
	Info operator+(const Info& t) {
		return Info(x + t.x, y + t.y, x2 + t.x2, y2 + t.y2, xy + t.xy, l + t.l);
	}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q;
	cin >> n >> q;
	
	vector<Info> d(n);
	for (int i = 0; i < n; i++) {
		f8 x, y;
		cin >> x >> y;
		d[i] = Info(x, y, x*x, y*y, x*y, 1);
	}
	lazy_segment<Info, Tag> S(d);
	
	auto move = [&](f8 a, f8 b) {
		return Tag(1, 0, a, 0, 1, b);
	};
	
	auto rotate = [&](f8 theta) {
		return Tag(cos(theta), -sin(theta), 0, sin(theta), cos(theta), 0);
	};
	
	auto zoom = [&](f8 lambda) {
		return Tag(lambda, 0, 0, 0, lambda, 0);
	};
	
	auto F1 = [&](f8 a, f8 b) {
		return move(a, b);
	};
	
	auto F2 = [&](f8 a, f8 b, f8 theta) {
		return move(-a, -b) * rotate(theta) * move(a, b);
	};
	
	auto F3 = [&](f8 a, f8 b, f8 lambda) {
		return move(-a, -b) * zoom(lambda) * move(a, b);
	};
	
	auto F4 = [&](f8 theta, f8 y0) {
		return move(0, -y0) * rotate(-theta) * Tag(1, 0, 0, 0, -1, 0) * rotate(theta) * move(0, y0);
	};
	
	auto F5 = [&](f8 theta, f8 y0) {
		return move(0, -y0) * rotate(-theta) * Tag(1, 0, 0, 0, 0, 0) * rotate(theta) * move(0, y0);
	};
	
	auto F6 = [&](Info o) {
		return make_pair(o.x/o.l, o.y/o.l);
	};
	
	auto F7 = [&](f8 a, f8 b, Info o) {
		return o.x2 + o.y2 + o.l*a*a + o.l*b*b - 2*a*o.x - 2*b*o.y;
	};

	for (int i = 0; i < q; i++) {
		int op, l, r;
		cin >> op >> l >> r, l--, r--;
		
		if (op == 1) {
			f8 a, b;
			cin >> a >> b;
			S.apply(l, r, F1(a, b));
		}
		
		if (op == 2) {
			f8 a, b, theta;
			cin >> a >> b >> theta;
			S.apply(l, r, F2(a, b, theta));
		}
		
		if (op == 3) {
			f8 a, b, lambda;
			cin >> a >> b >> lambda;
			S.apply(l, r, F3(a, b, lambda));
		}
		
		if (op == 4) {
			f8 theta, y0;
			cin >> theta >> y0;
			S.apply(l, r, F4(theta, y0));
		}
		
		if (op == 5) {
			f8 theta, y0;
			cin >> theta >> y0;
			S.apply(l, r, F5(theta, y0));
		}
		
		if (op == 6) {
			auto res = F6(S.query(l, r));
			printf("%.3lf %.3lf\n", res.first, res.second);
		}
		
		if (op == 7) {
			f8 a, b;
			cin >> a >> b;
			auto res = F7(a, b, S.query(l, r));
			printf("%.3lf\n", res);
		}
	}
	
	return 0;
}
```
::::
