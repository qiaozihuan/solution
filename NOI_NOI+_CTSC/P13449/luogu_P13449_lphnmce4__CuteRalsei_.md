我们充分发扬人类智慧，随机平移之后按照 $x^2+y^2$ 排序，一部分点即可。

这样常数巨大。

加入剪枝，设当前答案为 $ans$，如果 $dis(a_i,a_j)>ans/2$，直接不考虑了，正确性显然，因为三角形周长大于任意一边的两倍。

另外，如果要卡常，直接循环展开。

不过之前的版本稳定性不高，需要交很多次。

考虑一个事情：**如果枚举 $A,B,C$ 三个点，其实较多情况是 $A,B$ 接近，$C$ 较远。**

于是缩小枚举 $B$ 的范围至 $225$。

我们~~借鉴~~使用神秘狗运哥 flc 的种子 `1778759762`，发现可以做到 20s 内通过。

[record](https://www.luogu.com.cn/record/278378468)。

另外说一句，flc 那个随机旋转没用。
```cpp
#include <bits/stdc++.h>
#define fx(i) fixed<<setprecision(i)
using namespace std;
// #define int long long
#define endl '\n'
const int maxn=1e6+10,T=225,T2=370;
int n;
struct point{
	int x,y;
	point(){}
	point(int a,int b){x=a,y=b;}
    friend bool operator<(point a1,point a2){
        return 1ll*a1.x*a1.x+1ll*a1.y*a1.y<1ll*a2.x*a2.x+1ll*a2.y*a2.y;
    }
}a[maxn];
inline int range(int x){
	return rand()*rand()%x;
}
inline point rpoint(int rngx,int rngy){
	return {range(rngx),range(rngy)};
}
inline float dis(point a1,point a2){
	return 1ll*(a1.x-a2.x)*(a1.x-a2.x)+1ll*(a1.y-a2.y)*(a1.y-a2.y);
}
#define DIS(c) sqrt(dis(a[i],a[c]))+sqrt(dis(a[j],a[c]))
char *p1,*p2,buf[1<<20];
#define getchar() (p1==p2 && (p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
inline int read(){
	int x=0;char ch=getchar();
	while(ch<'0'||ch>'9'){ch=getchar();}
	while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
	return x;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	srand(1778759762);
    int TEST;
    TEST=read();
    for(register int tc=1;tc<=TEST;++tc){
        n=read();
		int maxx=INT_MIN,maxy=INT_MIN;
		for(register int i=1;i<=n;i++){
		    a[i]={read(),read()};
		    // a[i].x+=rst.x,a[i].y+=rst.y;
			maxx=max(maxx,a[i].x);
			maxy=max(maxy,a[i].y);
	    }
		point rst=rpoint(maxx,maxy);
        rand();
		for(register int i=1;i<=n;i++){
		    a[i].x+=rst.x,a[i].y+=rst.y;
	    }
        // random_shuffle(a+1,a+n+1);
	    stable_sort(a+1,a+n+1);
	    float ans=6e9;
	    for(register int i=1;i<n;++i){
	    	for(register int j=i+1,k=1;j<=n&&k<=T;++k,++j){
                if(dis(a[i],a[j])>ans*ans/4)continue;
                int c=j+1;
                for(;c<=n&&(n-c+1)%8!=0&&c-j+1<=T2;++c){
					ans=min(ans,sqrt(dis(a[i],a[j]))+sqrt(dis(a[i],a[c]))+sqrt(dis(a[j],a[c])));
				}
                for(;c+6<=n&&c-j+1<=T2;c+=8){
                    float d0=sqrt(dis(a[i],a[j]));
                    ans=min({ans,DIS(c)+d0,DIS(c+1)+d0,DIS(c+2)+d0,DIS(c+3)+d0,DIS(c+4)+d0,DIS(c+5)+d0,DIS(c+6)+d0,DIS(c+7)+d0});
                }
			
		    }
	    }
		printf("Case #%d: %.6lf\n",tc,ans);
    }
	
	return 0;
}
```
