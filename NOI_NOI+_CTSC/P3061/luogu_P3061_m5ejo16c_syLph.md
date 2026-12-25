### [USACO12DEC] Crazy Fences S

[题目传送门](https://www.luogu.com.cn/problem/P3061)

题意：在二维平面上有 $n$ 条线段，他们构成了若干个封闭区域和一个开放区域（线段不相交）。给定 $m$ 个点，求一个区域内最多有几个点。

解法：首先先求出所有的多边形，用线段表示，存在一个数组里。因为所有的线段全都是和其他线段首尾相连的，所以容易求出所有的多边形。

```c
void get_poly(){
    while(1){
        //v[i]表示边i已经被用过,a[i]存线段的具体数据，poly存tot个多边形组成的线段
        int p=1,t=1;
        while(v[p])p++; //找到最后一个没有标记过的边
        if(p>n)break;else v[p] = 1; //如果最后一个没有被标记过的边已经>n说明所有的多边形全部找完
        poi crt = a[p].b;//第一个点
        tot+=1,poly[tot][siz[tot]++] = a[p]; //把第一条边加入poly[tot]中
        while(1){
            t = 1;
            for(int i = p+1 ; i <= n ; i ++){
                if((a[i].a.x==crt.x&&a[i].a.y==crt.y)&&!v[i]) { //此时注意新找的边不能被取
                    v[i]=1,poly[tot][siz[tot]++]=a[i],crt=a[i].b,t++;break; //找一个相同的点，更新线段的端点
                }else if((a[i].b.x==crt.x&&a[i].b.y==crt.y)&&!v[i]) {
                    v[i]=1,poly[tot][siz[tot]++]=a[i],crt=a[i].a,t++;break;
                }
            }
            if(t==1)break;//如果t没有变化，说明没有找的新的边，目前这个多边形的边已经全部找完
        }
    }
}
```

然后，求出所有的 $m$ 个点在哪些多边形中。

这时直接用射线法求解即可。（从一个点往随便一个方向作一条射线，如果与多边形的交点个数是偶数，则在形外，如果是奇数则在形内。）

将所有的包含情况记录在 io 数组里面

```c
	for(int i = 1 ; i <= m ; i ++) {
        scanf("%d%d",&inp[i].x,&inp[i].y); //输入所有的点
    }
    for(int i = 1 ; i <= m ; i ++){
        for(int j = 1 ; j <= tot ; j ++){
            //直线为x = inp[i].x;方向向上
            int lx = inp[i].x,res=0;//res为交点个数
            for(int k = 0 ; k < siz[j] ; k ++){
                seg c = poly[j][k]; //多边形的边
                poi x1 = c.a,x2 = c.b;
                if(x1.x>x2.x)swap(x1,x2);//保证x1<x2
                if(x1.x==x2.x) continue;//特判，由于此题点不会在线段上，所以三点共线是直接判定在形外
                if(x1.x<=lx&&lx<x2.x){//当x1<=x<=x2时才可能相交
                    if(area(x1,inp[i],x2)) { //叉乘判断该点是否在线段的下面，如果交点在线段下面，则在多边形内（注意射线方向向上
                        res += 1; //不开LL见祖宗！
                    }
                }
            }
            if(res%2==1) {
                io[i][d[i]++] = j;//点i在多边形j中
            }
        }
    }
```

最后，求出所有的集合后，因为在同一个封闭区域中的点被多边形所包含的顺序相等，直接暴力比较一下，并查集将在同一个封闭区域内的点合并，计算一下元素个数最多的集合即可。

```c
int get(int x){
    if(x==fa[x])return x;
    return fa[x] = get(fa[x]);
}
void merge(int x,int y){
    x = get(x),y = get(y);
    if(x==y)return;
    fa[x] = y,sie[y] += sie[x];
}
//并查集板子，sie为子树大小

bool cmp(int x,int y){
    if(d[x]!=d[y]) return false;
    for(int i = 0 ; i < d[x] ; i ++){
        if(io[x][i] != io[y][i]) return false;
    } 
    return true;
}

//暴力比较

for(int i = 1 ; i < m ; i ++){
    for(int j = i + 1; j <= m ; j ++){
        if(cmp(i,j)) {
            merge(i,j);
        }
    }
}


//最后统计答案即可
```

附一组数据，答案是 4。

```
10 9
2 9 0 7
0 7 4 3
4 3 8 7
8 7 6 8
6 8 4 7
4 7 2 9
0 3 0 0
0 0 3 0
3 0 3 3 
3 3 0 3
2 7
4 5
6 7
1 1
1 2
2 1
2 2
-100 0
-91 0
```
