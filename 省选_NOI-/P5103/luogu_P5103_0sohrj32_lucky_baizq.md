**D.[P5103 [JOI 2016 Final] 断层 / Geologic Fault - 洛谷](https://www.luogu.com.cn/problem/P5103)**

算是抽象题目。 

题意：$Q$ 次操作：第 $i$ 次操作 $(1\le i\le Q)$ 可用位置 $X_i$，方向 $D_i$ 和变化量 $L_i$ 描述。$D_i = 1$ 或 $2$。具体来说：

- $D_i=1$：有一条过 $(X_i, 0)$，斜率为 $1$ 的直线，直线上方的所有点 $(x,y)$ 移动到 $(x+L_i, y+L_i)$。
- $D_i=2$：有一条过 $(X_i, 0)$，斜率为 $-1$ 的直线，直线上方的所有点 $(x,y)$ 移动到 $(x-L_i, y+L_i)$。

初始 $y=0$ 是地面，求最后 $y=0$ 这一层地面上是那些地层经过移动后所形成的。

题解:横纵坐标都在改变，好难求啊。考虑转一转。

![](https://cdn.luogu.com.cn/upload/image_hosting/1abgb2rf.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/qzflf7w4.png)

这是不是好操作了啊，怎么做的喵，我们大力把 $(x,y)\to(a=x-y,b=x+y)$，这样再来描叙一次操作：

- $D_i=1$：有一条过 $(X_i, 0)$，斜率为 $1$ 的直线，直线上方的所有点 $(x,y)$ 移动到 $(x, y+2\times L_i)$。
- $D_i=2$：有一条过 $(X_i, 0)$，斜率为 $-1$ 的直线，直线上方的所有点 $(x,y)$ 移动到 $(x-2\times L_i, y)$。

哇，好眉清目秀，再想想初始是啥么，倒着做在这里就会好做一些（由于题目所求）初始就是把 $(1,0),(2,0),(3,0),\dots,(n,0)$ 代一下公式，变成 $(1,1),(2,2),(3,3),\dots,(n,n)$。 

支持什么操作呢。

对操作 $1$，要求 $y-x\ge X_i$ 即 $a\ge X_i$ 的值将 $b$ 增大 $2\times L_i$；

对操作 $2$，要求 $x+y\ge X_i$ 即 $b\ge X_i$ 的值将 $a$ 减少 $2\times L_i$。

线段树上二分即可。~~建议降蓝bush~~。

Code：哪有小孩天天哭，哪有恋爱回回输。
  
  ```
  #include<bits/stdc++.h>
  #define int long long
  using namespace std;
  
  const int N=500010;
  
  int n,q,x,d,l,xx[N],dd[N],ll[N];
  
  struct jcd{
  
  int mn[N<<2],laz[N<<2];
  
  void he(int p){
  	mn[p]=max(mn[p<<1],mn[p<<1|1]);
  }
  
  void pu(int p,int k){
  	laz[p]+=k;
  	mn[p]+=k;
  }
  
  void push(int p){
  	if(laz[p]){
  		pu(p<<1,laz[p]);
  		pu(p<<1|1,laz[p]);
  		laz[p]=0;
  	}
  }
  
  void build(int p,int l,int r){
  	if(l==r){
  		mn[p]=l;return ;
  	}
  	int mid=(l+r)>>1;
  	build(p<<1,l,mid);
  	build(p<<1|1,mid+1,r);
  	he(p);
  }
  
  void jia(int p,int l,int r,int x,int y,int k){
  	if(l>y||x>r||x>y)return ;
  	if(x<=l&&r<=y){
  		laz[p]+=k;mn[p]+=k;
  		return ;
  	}
  	push(p);
  	int mid=(l+r)>>1;
  	jia(p<<1,l,mid,x,y,k);
  	jia(p<<1|1,mid+1,r,x,y,k);
  	he(p);
  }
  
  int wen(int p,int l,int r,int k){
  	if(l==r){
  		if(mn[p]<=k)l++;
  		return l;
  	}push(p);
  	int mid=(l+r)>>1;
  	if(mn[p<<1]<=k)return wen(p<<1|1,mid+1,r,k);
  	else return wen(p<<1,l,mid,k); 
  }
  
  int qiu(int p,int l,int r,int x){
  	if(l==r){
  		return mn[p];
  	}push(p);
  	int mid=(l+r)>>1;
  	if(x<=mid)return qiu(p<<1,l,mid,x);
  	return qiu(p<<1|1,mid+1,r,x); 
  }
  
  }X,Y;
  
  signed main(){
  	ios::sync_with_stdio(0);
  	cin.tie(0);cout.tie(0);
  	cin>>n>>q;
  	X.build(1,1,n);Y.build(1,1,n);
  	for(int i=1;i<=q;i++)
  		cin>>xx[i]>>dd[i]>>ll[i];
  	for(int i=q;i;i--){
  		x=xx[i],d=dd[i],l=ll[i];
  		if(d==1){
  			int p=X.wen(1,1,n,x)-1;
  			Y.jia(1,1,n,1,p,-2*l);
  		}
  		if(d==2){
  			int p=Y.wen(1,1,n,x);
  			X.jia(1,1,n,p,n,2*l);
  		}
  	}
  	for(int i=1;i<=n;i++){
  		cout<<((X.qiu(1,1,n,i)-Y.qiu(1,1,n,i))>>1)<<"\n";
  	}
  	return 0;
  } 
  ```
