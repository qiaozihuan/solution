考虑对每个图形分别考虑。

### 三角形

这玩意本身就是一个可以围成的图形，也就是三角形的三个顶点。

不难发现只有三角形在两边的时候一条边才在凸包上，其他的情况都是只经过顶点与底边。

所以我们直接将三角形的三个点加进点集即可。若左下角为 $(x, y)$，三点即为 $(x, y), (x + 1, y), (x + \dfrac{1}{2}, y - \dfrac{\sqrt 3}{2})$。

### 正方形

与三角形同理，但不同的是上下两条边都会作为凸包。

同理直接将四个顶点加入点集。若左下角坐标为 $(x, y)$，四个点即为 $(x, y), (x + 1, y), (x, y - 1), (x + 1, y - 1)$。

### 圆形

这里就比较复杂了。我们需要考虑圆形左右的两个半圆都有可能作为答案，还有圆上下的两个点，这些都要加进点集里面。

考虑如何求出圆上的点，显然 $r = 0.5$。

我们想到，可以联系一下单位圆上的点，枚举每一个弧度，也就是枚举弧度为 $\alpha$，圆心在 $(0,0)$ 的单位圆上的点即为 $(\cos \alpha, \sin \alpha)$。

那么一般化，圆心在 $(x, y)$ 的单位圆上的点为 $(x + \cos \alpha, y + \sin \alpha)$；不难发现半径为 $0.5$ 其实就是单位圆缩小一半，坐标即为 $(x + \dfrac{\cos \alpha}{2}, y + \dfrac{\sin \alpha}{2})$。

枚举弧度还是太麻烦了，因为要约定 $\pi$ 的精度。我们直接将弧度转化为角度，$\beta \deg = \alpha \times \dfrac{\pi}{180}$。

这下我们只需要约定枚举角度时的增量精度了，推荐设为 $0.01$。

最后我们再上一个二维凸包，这玩意就解决了。

::::info[Code]
```cpp
scanf ("%d\n", &nn);
	for (int i = 1; i <= nn; ++i) {
		char ch;
		scanf ("%c", &ch);
		// 此处用的并非题解的左下角，而是将其固定在 x 轴上。 
		if (ch == 'T') {
			// 三角形 
			Insert (i, 0);
			Insert (i + 1, 0);
			Insert (i + 0.5, sqr3 / 2.0);
		} else if (ch == 'S') {
			// 正方形 
			Insert (i, 0);
			Insert (i, 1);
			Insert (i + 1, 0);
			Insert (i + 1, 1);
		} 
    	else {
    		// 圆 
			for (double j = 0; j <= 360; j += 0.01) Insert (i + 0.5 + 0.5 * cos (j * pi / 180), 0.5 + 0.5 * sin (j * pi / 180));
		}
	}
	sort (a + 2, a + n + 1, [](Node A, Node B){
		double cross = Cross (a[1], A, a[1], B);
		return (cross > 0) ? 1 : (cross == 0 && Dis (a[0], A) < Dis (a[0], B));
	});
	st[++top] = a[1];
	for (int i = 2; i <= n; ++i) {
		while (top > 1 && Cross (st[top - 1], st[top], st[top], a[i]) <= 0) top--;
		st[++top] = a[i]; 
	}
	st[++top] = a[1];
	for (int i = 1; i < top; ++i) ans += Dis (st[i], st[i + 1]);
	printf ("%.6lf", ans);
```
::::
