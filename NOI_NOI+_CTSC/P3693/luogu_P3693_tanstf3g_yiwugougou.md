upd on 10/9: @[Super\_Diu](luogu://user/1057013) 又把我的代码叉掉了。

upd on 10/21：@@[yuhong056](https://www.luogu.com.cn/user/1070026) 叉掉了我的代码。

在此鸣谢 @[Super\_Diu](luogu://user/1057013) 和 @[yuhong056](https://www.luogu.com.cn/user/1070026)
 指出了我的错误。

欢迎来 hack 我的代码。

### 题目简述：
琪露诺会进行 $5$ 种操作。

第一种：冰雪弹幕。

她会向一个方向发射一个长度为 $s$ 的冰雪弹幕，被击中的地方会增加冷冻值，当冷冻值为 $4$ 时不在增加。

第二种：收集冰砖。

她会将地图上所有冷冻值为 $4$ 的点收集，并将它们变成冰砖并放入库存，被收集的点的冷冻值变为 $0$。

第三种：放冰砖。

她会在一个地方放置冰砖，其中有两个需要特判的地方。

1\. 若此时她没有冰砖库存，则输出 `CIRNO HAS NO ICE_BLOCK`。

2\. 若此时她放置的冰砖悬空了，则输出 `BAKA CIRNO,CAN'T PUT HERE`。

3\. 除上面两个操作之外，她都会放下冰砖。此时需要判断这个冰砖放在了墙外面，还是房子里面，还是正好放置在墙上。

第四种：移除冰砖。

她会移除一个地方的冰砖。若此地没有冰砖，则输出 `BAKA CIRNO,THERE IS NO ICE_BLOCK`。

否则，移除这个冰砖，库存 +1。

此时，若移除冰砖后，有一块或几块冰砖悬空了，则它们会被摔碎。

第五种：盖屋顶。

这个操作第一步需要先给你的房子盖上屋顶，高度为你墙上的最高冰砖高度再 +1。

然后你要移除房子里和房子外的所有冰砖。若在此过程中，移除一个冰砖会使其他冰砖塌陷，则要先移除他先的冰砖（因为题面上说 `在移除过程中，琪露诺会尽可能让更少的冰砖摔碎。`）。若在移除过程中，屋顶塌陷，则输出 `SORRY CIRNO,HOUSE IS BROKEN WHEN REMOVING BLOCKS`。

然后你要找到一个门。这个门不能再墙角处。如果没有则要挖一个。

然后你要对除了门以外的墙上的空缺补回来。若冰砖不足，则输出 `SORRY CIRNO,NOT ENOUGH ICE_BLOCKS TO FIX THE WALL`。

然后你要先输出 `GOOD JOB CIRNO,SUCCESSFULLY BUILT THE HOUSE`。

最后你要判断这个房子是否有门（就是在不挖门的情况下有门），这个房子是否需要补，这个房子的墙角是否完整。当这个房子有门且门在中间，墙不需要补，墙角也完好的时候，要输出 `CIRNO IS PERFECT!`。

## 思路与代码

第一个操作很简单，就是直接模拟即可。

```cpp
int r,c,d,s;
cin>>r>>c>>d>>s;
r++;
c++;
int ans=0;
for(int i=0;i<=s;i++){
    int nx=r+fang[d].first*i,ny=c+fang[d].second*i;
    if(nx>n || ny>n || nx<1 || ny<1 || mp[nx][ny][1]==1){//判断是否越界
        break;
    }
    if(cold[nx][ny]<4){
        ans++;
    }
    cold[nx][ny]++;
    cold[nx][ny]=min(cold[nx][ny],4);
}
cout<<"CIRNO FREEZED "<<ans<<" BLOCK(S)\n";
```

第二个收集操作更简单，直接遍历就行，没什么需要注意的。

```cpp
int ans=0;
for(int i=1;i<=n;i++){
    for(int j=1;j<=n;j++){
        if(cold[i][j]==4){
            cold[i][j]=0;
            ans++;
            cun++;
        }
    }
}
cout<<"CIRNO MADE "<<ans<<" ICE BLOCK(S),NOW SHE HAS "<<cun<<" ICE BLOCK(S)\n";
```

第三个操作放冰砖，除了放地上冷冻度归零意外，就没什么要注意的了。

判断有些多。

```cpp
int r,c,h;
cin>>r>>c>>h;
r++;
c++;
h++;
if(cun==0){
  cout<<"CIRNO HAS NO ICE_BLOCK\n";
}else if(mp[r][c][h] || (!mp[r-1][c][h] && !mp[r][c-1][h] && !mp[r][c+1][h] && !mp[r+1][c][h] && !mp[r][c][h-1] && !mp[r][c][h+1] && h!=1)){
  cout<<"BAKA CIRNO,CAN'T PUT HERE\n";
}else if(r<hr || r>hr+hx-1 || c<hc || c>hc+hy-1){
  mp[r][c][h]=1;
  if(h==1){
      cold[r][c]=0;
  }
  cun--;
  cout<<"CIRNO MISSED THE PLACE\n";
}else if(hr<r && r<=hr+hx-2 && c>hc && c<=hc+hy-2){
  mp[r][c][h]=1;
  if(h==1){
      cold[r][c]=0;
  }
  cun--;
  cout<<"CIRNO PUT AN ICE_BLOCK INSIDE THE HOUSE\n";
}else{
  mp[r][c][h]=1;
  if(h==1){
      cold[r][c]=0;
  }
  cun--;
  cout<<"CIRNO SUCCESSFULLY PUT AN ICE_BLOCK,NOW SHE HAS "<<cun<<" ICE_BLOCK(S)\n";
}
```

第四个操作，拿走冰砖。

这边就是悬空导致震碎冰砖很难受。

悬空代码：

```cpp
bool check(int r,int c,int h){//判断是否悬空
    if(c<1 || r<1 || h<1 || c>n || r>n || h>hm){
        return false;
    }
    if(!mp[r][c][h]){
        return false;
    }
    if(vis[r][c][h]){
        return false;
    }
    vis[r][c][h]=1;
    sum_sui_4++;
    if(h==1){
        return true;
    }
    if(check(r-1,c,h) || check(r+1,c,h) || check(r,c-1,h) || check(r,c+1,h) || check(r,c,h-1) || check(r,c,h+1)){
        return true;
    }
    return false;
}
void del(){//悬空的删除
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            for(int k=1;k<=hm;k++){
                if(vis[i][j][k]){
                    mp[i][j][k]=0;
                }
            }
        }
    }
}
```

主函数：

```cpp
int r,c,h;
cin>>r>>c>>h;
r++;
c++;
h++;
if(!mp[r][c][h]){
    cout<<"BAKA CIRNO,THERE IS NO ICE_BLOCK\n";
}else{
    int sui=0;
    mp[r][c][h]=0;
    cun++;
    if(mp[r][c][h+1]){
        if(!check(r,c,h+1)){
            sui+=sum_sui_4;
            del();
        }
        sum_sui_4=0;
         memset(vis,0,sizeof(vis));
    }
    if(mp[r][c][h-1]){
        if(!check(r,c,h-1)){
            sui+=sum_sui_4;
            del();
        }
        sum_sui_4=0;
         memset(vis,0,sizeof(vis));
    }
    if(mp[r-1][c][h]){
        if(!check(r-1,c,h)){
            sui+=sum_sui_4;
            del();
        }
        sum_sui_4=0;
         memset(vis,0,sizeof(vis));
    }
    if(mp[r+1][c][h]){
        if(!check(r+1,c,h)){
            sui+=sum_sui_4;
            del();
        }
        sum_sui_4=0;
         memset(vis,0,sizeof(vis));
    }
    if(mp[r][c-1][h]){
        if(!check(r,c-1,h)){
            sui+=sum_sui_4;
            del();
        }
        sum_sui_4=0;
         memset(vis,0,sizeof(vis));
    }
    if(mp[r][c+1][h]){
        if(!check(r,c+1,h)){
            sui+=sum_sui_4;
            del();
        }
        sum_sui_4=0;
         memset(vis,0,sizeof(vis));
    }
    if(sui){
        cout<<"CIRNO REMOVED AN ICE_BLOCK,AND "<<sui<<" BLOCK(S) ARE BROKEN\n";
    }else{
        cout<<"CIRNO REMOVED AN ICE_BLOCK\n";    
    }
}
```

好的，最难的操作来了：

盖屋顶！！！

这边我建议把他拆分为多个操作。

1\. 找到墙壁的最高值。

这个很简单，枚举一下就行。

```cpp
for(int i=hr;i<=hr+hx-1;i++){
    for(int j=hc;j<=hc+hy-1;j++){
        if(i!=hr && i!=hr+hx-1 && j!=hc && j!=hc+hy-1){
            continue;
        }
        for(int k=hm;k>=1;k--){
            if(mp[i][j][k]){
                maxh=max(maxh,k);
                break;
            }
        }
    }
}
```

2\. 盖屋顶，这个很简单。

```cpp
for(int i=hr;i<=hr+hx-1;i++){
    for(int j=hc;j<=hc+hy-1;j++){
        if(!mp[i][j][maxh+1]){
            mp[i][j][maxh+1]=2;
            cun--;
            if(cun<0){
                cout<<"SORRY CIRNO,NOT ENOUGH ICE_BLOCK(S) TO MAKE ROOF\n";
                return 0;
            }
        }else{
            mp[i][j][maxh+1]=2;
        }
    }
}
if(maxh<2 || (hx-2)*(hy-2)*maxh<2){//注意：这玩意要放在后面判断
    cout<<"SORRY CIRNO,HOUSE IS TOO SMALL\n";
    return 0;
}
```

3\. 扔冰砖，这个有一个细节，其他的和第四个操作差不多，就是后面判断的时候你需要先输出你内外扔了多少个才判断屋顶知否坍塌。

check 前面有了，这里就只贴 del\_roof 和主函数了。

```
void del_roof(){
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            for(int k=1;k<=hm;k++){
                if(vis[i][j][k]){
                    if((i==hr && j>=hc &&  j<=hc+hy-1) || (i==hr+hx-1 && j>=hc &&  j<=hc+hy-1) || (j==hc && i>=hr &&  i<=hr+hx-1) || (j==hc+hy-1 && i>=hr &&  i<=hr+hx-1)){
                        continue;
                    }else if(mp[i][j][k]==2){
                        wudingzhale=true;//要先定个变量存着，后面再判断。
                    }else{
                        if(i<hr || i>hr+hx-1 || j<hc || j>hc+hy-1 || k>maxh){
                            if(mp[i][j][k]){
                                wai++;
                            }
                        }else{
                            if(mp[i][j][k]){
                                nei++;
                            }
                        }
                        if(mp[i][j][k]){
                            mp[i][j][k]=0;
                            cun++;
                        }
                    }
                }
            }
        }
    }
}
```

```cpp
for(int i=1;i<=n;i++){
    for(int j=1;j<=n;j++){
        for(int h=1;h<=hm;h++){
            if((i==hr && j>=hc &&  j<=hc+hy-1) || (i==hr+hx-1 && j>=hc &&  j<=hc+hy-1) || (j==hc && i>=hr &&  i<=hr+hx-1) || (j==hc+hy-1 && i>=hr &&  i<=hr+hx-1) || mp[i][j][h]==2){
                continue;
            }
            if(i<hr || i>hr+hx-1 || j<hc || j>hc+hy-1 || h>maxh){
                if(mp[i][j][h]){
                    wai++;
                }
            }else{
                if(mp[i][j][h]){
                    nei++;
                }
            }
            if(mp[i][j][h]){
                mp[i][j][h]=0;
                cun++;
            }
            if(mp[i][j][h+1]){
                if(!check(i,j,h+1)){
                    del_roof();
                }
                 memset(vis,0,sizeof(vis));
            }
            if(mp[i-1][j][h]){
                if(!check(i-1,j,h)){
                    del_roof();
                }
                 memset(vis,0,sizeof(vis));
            }
            if(mp[i+1][j][h]){
                if(!check(i+1,j,h)){
                    del_roof();
                }
                 memset(vis,0,sizeof(vis));
            }
            if(mp[i][j-1][h]){
                if(!check(i,j-1,h)){
                    del_roof();
                }
                 memset(vis,0,sizeof(vis));
            }
            if(mp[i][j+1][h]){
                if(!check(i,j+1,h)){
                    del_roof();
                }
                 memset(vis,0,sizeof(vis));
            }
        }
    }
}
cout<<nei<<" ICE_BLOCK(S) INSIDE THE HOUSE NEED TO BE REMOVED\n";
cout<<wai<<" ICE_BLOCK(S) OUTSIDE THE HOUSE NEED TO BE REMOVED\n";
if(wudingzhale){
    cout<<"SORRY CIRNO,HOUSE IS BROKEN WHEN REMOVING BLOCKS\n";
    return 0;
}
```

4\. 最难的小步骤：找门。

他有两大难点。

(1)：你的门的位置会影响你什么是墙，关键就是当你们在靠角落时，你靠着的角落那两个要放冰砖的位置视为墙。更阴间的时，当你需要开凿门时，若你的门还在靠角落位置，则只有你开凿门前空缺的冰砖旁边的角落的该放冰砖的位置视为墙。

(2)：当有多个门选择时，你还要记录选择这个门的代价。开凿门时也一样。

代码：

```cpp
int drx=0,dry=0;
long long maxcost=1e9,bmc=1e9;
bool per=false,door_was_ok=false;
for(int i=hr;i<=hr+hx-1;i++){
    for(int j=hc;j<=hc+hy-1;j++){
        if(i!=hr && i!=hr+hx-1 && j!=hc && j!=hc+hy-1){
            continue;
        }
        if((i==hr && j==hc) || (i==hr && j==hc+hy-1) || (i==hr+hx-1 && j==hc) || (i==hr+hx-1 && j==hc+hy-1)){
            continue;
        }
        if(mp[i][j][1]==mp[i][j][2] && mp[i][j][1]==0){
            long long cost_bing=0;
            for(int k=hr;k<=hr+hx-1;k++){
                for(int o=hc;o<=hc+hy-1;o++){
                    if(k!=hr && k!=hr+hx-1 && o!=hc && o!=hc+hy-1){
                        continue;
                    }
                    if((k==hr && o==hc) || (k==hr && o==hc+hy-1) || (k==hr+hx-1 && o==hc) || (k==hr+hx-1 && o==hc+hy-1)){
                        continue;
                    }
                    for(int h=1;h<=maxh;h++){
                        if(k==i && o==j && (h==1 || h==2)){
                            continue;
                        }
                        if(!mp[k][o][h]){
                            cost_bing++;
                        }
                    }
                }
            }
            const int corner[4][2]={{hr,hc},{hr+hx-1,hc},{hr,hc+hy-1},{hr+hx-1,hc+hy-1}};
            for(int x=0;x<4;x++){
                int ni=corner[x][0],nj=corner[x][1];
                if(ni==i && nj==j){
                    continue;
                }
                for(int h=1;h<=maxh;h++){
                    if(mp[ni][nj][h]==0){
                        cost_bing++;
                    }
                }
            }
            int jv=0;
            if(i==hr || i==hr+hx-1){
                int mid1=hc+(hy-1)/2,mid2=hc+hy/2;
                jv=min(abs(j-mid1),abs(j-mid2));
            }else{
                int mid1=hr+(hx-1)/2,mid2=hr+hx/2;
                jv=min(abs(i-mid1),abs(i-mid2));
            }
            if(cost_bing<maxcost || (cost_bing==maxcost && jv<bmc)){
                maxcost=cost_bing;
                bmc=jv;
                drx=i;
                dry=j;
                door_was_ok=true;
                per=false;
                if(i==hr || i==hr+hx-1){
                    int mid1=hc+(hy-1)/2,mid2=hc+hy/2;
                    if(j==mid1 || j==mid2){
                        per=true;
                    }
                }else{
                    int mid1=hr+(hx-1)/2,mid2=hr+hx/2;
                    if(i==mid1 || i==mid2){
                        per=true;
                    }
                }
            }
        }
    }
}
if(!door_was_ok){
    long long maxcost=1e9,bmc=1e9;
    for(int i=hr;i<=hr+hx-1;i++){
        for(int j=hc;j<=hc+hy-1;j++){
            if(i!=hr && i!=hr+hx-1 && j!=hc && j!=hc+hy-1){
                continue;
            }
            if((i==hr && j==hc) || (i==hr && j==hc+hy-1) || (i==hr+hx-1 && j==hc) || (i==hr+hx-1 && j==hc+hy-1)){
                continue;
            }
            long long cost_bing=0;
            if(mp[i][j][1]==0){
                cost_bing--;
            }
            if(mp[i][j][2]==0){
                cost_bing--;
            }
            for(int k=hr;k<=hr+hx-1;k++){
                for(int o=hc;o<=hc+hy-1;o++){
                    if(k!=hr && k!=hr+hx-1 && o!=hc && o!=hc+hy-1){
                        continue;
                    }
                    if((k==hr && o==hc) || (k==hr && o==hc+hy-1) || (k==hr+hx-1 && o==hc) || (k==hr+hx-1 && o==hc+hy-1)){
                        continue;
                    }
                    for(int h=1;h<=maxh;h++){
                        if(k==i && o==j && (h==1 || h==2)){
                            continue;
                        }
                        if(!mp[k][o][h]){
                            cost_bing++;
                        }
                    }
                }
            }
            const int corner[4][2]={{hr,hc},{hr+hx-1,hc},{hr,hc+hy-1},{hr+hx-1,hc+hy-1}};
            for(int x=0;x<4;x++){
                int ni=corner[x][0],nj=corner[x][1];
                if(ni==i && nj==j){
                    continue;
                }
                for(int h=1;h<=maxh;h++){
                    if(mp[ni][nj][h]==0){
                        cost_bing++;
                    }
                }
            }
            int jv=0;
            if(i==hr || i==hr+hx-1){
                int mid1=hc+(hy-1)/2,mid2=hc+hy/2;
                jv=min(abs(j-mid1),abs(j-mid2));
            }else{
                int mid1=hr+(hx-1)/2,mid2=hr+hx/2;
                jv=min(abs(i-mid1),abs(i-mid2));
            }
            if(cost_bing<maxcost || (cost_bing==maxcost && jv<bmc)){
                maxcost=cost_bing;
                bmc=jv;
                drx=i;
                dry=j;
            }
        }
    }
    if(mp[drx][dry][1]!=0){
        mp[drx][dry][1]=4;
        cun++;
    }else{
        mp[drx][dry][1]=3;
    }
    if(mp[drx][dry][2]!=0){
        mp[drx][dry][2]=4;
        cun++;
    }else{
        mp[drx][dry][2]=3;
    }
}else{
    mp[drx][dry][1]=mp[drx][dry][2]=3;
}
```

第五个：看墙的缺口。

这个呢就是会更据门的位置而影响，本身没什么难度，但因为门很阴间，所以你的找门代码若出错，他一般都是会反应到找缺口上的。

```cpp
long long sum=0;
for(int i=hr;i<=hr+hx-1;i++){
    for(int j=hc;j<=hc+hy-1;j++){
        if((i==hr && j==hc) || (i==hr && j==hc+hy-1) || (i==hr+hx-1 && j==hc) || (i==hr+hx-1 && j==hc+hy-1)){
            for(int k=1;k<=maxh;k++){
                if(!mp[i][j][k] && (mp[i][j+1][k]==3 || mp[i+1][j][k]==3 || mp[i][j-1][k]==3 || mp[i-1][j][k]==3)){
                    sum++;
                }
            }
            continue;
        }
        if(i!=hr && i!=hr+hx-1 && j!=hc && j!=hc+hy-1){
            continue;
        }
        for(int k=1;k<=maxh;k++){
            if(i==drx && j==dry && (k==1 || k==2)){
                continue;
            }
            if(mp[i][j][k]==0){
                sum++;
            }
        }
    }
}
if(sum>cun){
    cout<<"SORRY CIRNO,NOT ENOUGH ICE_BLOCKS TO FIX THE WALL\n";
    return 0;
}
```

最后一个，判断完美。

除了墙角其他的都不难。

墙角就是一个难点，关键就是你判断玩要修补后，你要减去他的修补个数，还有当你的库存小于修补个数时，你还要把它与 $0$ 取最小值。

```cpp
cout<<"GOOD JOB CIRNO,SUCCESSFULLY BUILT THE HOUSE\n";
bool flagw=false,flagc=false;
if(door_was_ok){
    cout<<"DOOR IS OK\n";
}else{
    cout<<"HOUSE HAS NO DOOR\n";
}
if(sum>0){
    cout<<"WALL NEED TO BE FIXED\n";
}else{
    flagw=true;
    cout<<"WALL IS OK\n";
}
int csum=0;
if(check_corner(drx,dry)){
    flagc=true;    
    cout<<"CORNER IS OK\n";
}else{
    cout<<"CORNER NEED TO BE FIXED\n";
    const int corner[4][2]={{hr,hc},{hr+hx-1,hc},{hr,hc+hy-1},{hr+hx-1,hc+hy-1}};
    for(int h=1;h<=maxh;h++){
        for(int x=0;x<4;x++){
            int i=corner[x][0],j=corner[x][1];
            if(mp[i][j][h]==0 && mp[i][j+1][h]!=3 && mp[i+1][j][h]!=3 && mp[i][j-1][h]!=3 && mp[i-1][j][h]!=3){
                csum++;
            }
        }
    }
    if(cun-sum<csum){
        csum=cun-sum;
    }
}
cout<<"CIRNO FINALLY HAS "<<cun-sum-csum<<" ICE_BLOCK(S)\n";
if(per && flagw && flagc && nei==0 && wai==0){
    cout<<"CIRNO IS PERFECT!\n";
}
```

终于做完了！！！

完整代码：

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const pair<int,int> fang[8]={{-1,0},{-1,-1},{0,-1},{1,-1},{1,0},{1,1},{0,1},{-1,1}};
int n,hm,hr,hc,hx,hy,m,cun=0;
int cold[25][25];
int mp[25][25][25];
bool vis[25][25][25];
int sum_sui_4=0;
bool check(int r,int c,int h){
    if(c<1 || r<1 || h<1 || c>n || r>n || h>hm){
        return false;
    }
    if(!mp[r][c][h]){
        return false;
    }
    if(vis[r][c][h]){
        return false;
    }
    vis[r][c][h]=1;
    sum_sui_4++;
    if(h==1){
        return true;
    }
    if(check(r-1,c,h) || check(r+1,c,h) || check(r,c-1,h) || check(r,c+1,h) || check(r,c,h-1) || check(r,c,h+1)){
        return true;
    }
    return false;
}
void del(){
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            for(int k=1;k<=hm;k++){
                if(vis[i][j][k]){
                    mp[i][j][k]=0;
                }
            }
        }
    }
}
int nei=0,wai=0;
int maxh=0;
bool wudingzhale=false;
void del_roof(){
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            for(int k=1;k<=hm;k++){
                if(vis[i][j][k]){
                    if((i==hr && j>=hc &&  j<=hc+hy-1) || (i==hr+hx-1 && j>=hc &&  j<=hc+hy-1) || (j==hc && i>=hr &&  i<=hr+hx-1) || (j==hc+hy-1 && i>=hr &&  i<=hr+hx-1)){
                        continue;
                    }else if(mp[i][j][k]==2){
                        wudingzhale=true;
                    }else{
                        if(i<hr || i>hr+hx-1 || j<hc || j>hc+hy-1 || k>maxh){
                            if(mp[i][j][k]){
                                wai++;
                            }
                        }else{
                            if(mp[i][j][k]){
                                nei++;
                            }
                        }
                        if(mp[i][j][k]){
                            mp[i][j][k]=0;
                            cun++;
                        }
                    }
                }
            }
        }
    }
}
bool check_corner(int drx,int dry){
    const int corner[4][2]={{hr,hc},{hr+hx-1,hc},{hr,hc+hy-1},{hr+hx-1,hc+hy-1}};
    for(int h=1;h<=maxh;h++){
        for(int x=0;x<4;x++){
            int i=corner[x][0],j=corner[x][1];
            if(mp[i][j][h]==0 && mp[i][j+1][h]!=3 && mp[i+1][j][h]!=3 && mp[i][j-1][h]!=3 && mp[i-1][j][h]!=3){
                return false;
            }
        }
    }
    return true;
}
int main(){
    cin>>n>>hm>>hr>>hc>>hx>>hy>>m;
    hr++;
    hc++;
    while(m--){
        string op;
        cin>>op;
        if(op[0]=='I'){
            int r,c,d,s;
            cin>>r>>c>>d>>s;
            r++;
            c++;
            int ans=0;
            for(int i=0;i<=s;i++){
                int nx=r+fang[d].first*i,ny=c+fang[d].second*i;
                if(nx>n || ny>n || nx<1 || ny<1 || mp[nx][ny][1]==1){
                    break;
                }
                if(cold[nx][ny]<4){
                    ans++;
                }
                cold[nx][ny]++;
                cold[nx][ny]=min(cold[nx][ny],4);
            }
            cout<<"CIRNO FREEZED "<<ans<<" BLOCK(S)\n";
        }else if(op=="MAKE_ICE_BLOCK"){
            int ans=0;
            for(int i=1;i<=n;i++){
                for(int j=1;j<=n;j++){
                    if(cold[i][j]==4){
                        cold[i][j]=0;
                        ans++;
                        cun++;
                    }
                }
            }
            cout<<"CIRNO MADE "<<ans<<" ICE BLOCK(S),NOW SHE HAS "<<cun<<" ICE BLOCK(S)\n";
        }else if(op=="PUT_ICE_BLOCK"){
            int r,c,h;
            cin>>r>>c>>h;
            r++;
            c++;
            h++;
            if(cun==0){
                cout<<"CIRNO HAS NO ICE_BLOCK\n";
            }else if(mp[r][c][h] || (!mp[r-1][c][h] && !mp[r][c-1][h] && !mp[r][c+1][h] && !mp[r+1][c][h] && !mp[r][c][h-1] && !mp[r][c][h+1] && h!=1)){
                cout<<"BAKA CIRNO,CAN'T PUT HERE\n";
            }else if(r<hr || r>hr+hx-1 || c<hc || c>hc+hy-1){
                mp[r][c][h]=1;
                if(h==1){
                    cold[r][c]=0;
                }
                cun--;
                cout<<"CIRNO MISSED THE PLACE\n";
            }else if(hr<r && r<=hr+hx-2 && c>hc && c<=hc+hy-2){
                mp[r][c][h]=1;
                if(h==1){
                    cold[r][c]=0;
                }
                cun--;
                cout<<"CIRNO PUT AN ICE_BLOCK INSIDE THE HOUSE\n";
            }else{
                mp[r][c][h]=1;
                if(h==1){
                    cold[r][c]=0;
                }
                cun--;
                cout<<"CIRNO SUCCESSFULLY PUT AN ICE_BLOCK,NOW SHE HAS "<<cun<<" ICE_BLOCK(S)\n";
            }
        }else if(op=="REMOVE_ICE_BLOCK"){
            int r,c,h;
            cin>>r>>c>>h;
            r++;
            c++;
            h++;
            if(!mp[r][c][h]){
                cout<<"BAKA CIRNO,THERE IS NO ICE_BLOCK\n";
            }else{
                int sui=0;
                mp[r][c][h]=0;
                cun++;
                if(mp[r][c][h+1]){
                    if(!check(r,c,h+1)){
                        sui+=sum_sui_4;
                        del();
                    }
                    sum_sui_4=0;
                     memset(vis,0,sizeof(vis));
                }
                if(mp[r][c][h-1]){
                    if(!check(r,c,h-1)){
                        sui+=sum_sui_4;
                        del();
                    }
                    sum_sui_4=0;
                     memset(vis,0,sizeof(vis));
                }
                if(mp[r-1][c][h]){
                    if(!check(r-1,c,h)){
                        sui+=sum_sui_4;
                        del();
                    }
                    sum_sui_4=0;
                     memset(vis,0,sizeof(vis));
                }
                if(mp[r+1][c][h]){
                    if(!check(r+1,c,h)){
                        sui+=sum_sui_4;
                        del();
                    }
                    sum_sui_4=0;
                     memset(vis,0,sizeof(vis));
                }
                if(mp[r][c-1][h]){
                    if(!check(r,c-1,h)){
                        sui+=sum_sui_4;
                        del();
                    }
                    sum_sui_4=0;
                     memset(vis,0,sizeof(vis));
                }
                if(mp[r][c+1][h]){
                    if(!check(r,c+1,h)){
                        sui+=sum_sui_4;
                        del();
                    }
                    sum_sui_4=0;
                     memset(vis,0,sizeof(vis));
                }
                if(sui){
                    cout<<"CIRNO REMOVED AN ICE_BLOCK,AND "<<sui<<" BLOCK(S) ARE BROKEN\n";
                }else{
                    cout<<"CIRNO REMOVED AN ICE_BLOCK\n";    
                }
            }
        }else{
            maxh=0;
            nei=wai=0;
            wudingzhale=false;
            //------------------------------------------------找屋顶
            for(int i=hr;i<=hr+hx-1;i++){
                for(int j=hc;j<=hc+hy-1;j++){
                    if(i!=hr && i!=hr+hx-1 && j!=hc && j!=hc+hy-1){
                        continue;
                    }
                    for(int k=hm;k>=1;k--){
                        if(mp[i][j][k]){
                            maxh=max(maxh,k);
                            break;
                        }
                    }
                }
            }
            //-----------------------------------------------盖屋顶
            for(int i=hr;i<=hr+hx-1;i++){
                for(int j=hc;j<=hc+hy-1;j++){
                    if(!mp[i][j][maxh+1]){
                        mp[i][j][maxh+1]=2;
                        cun--;
                        if(cun<0){
                            cout<<"SORRY CIRNO,NOT ENOUGH ICE_BLOCK(S) TO MAKE ROOF\n";
                            return 0;
                        }
                    }else{
                        mp[i][j][maxh+1]=2;
                    }
                }
            }
            if(maxh<2 || (hx-2)*(hy-2)*maxh<2){
                cout<<"SORRY CIRNO,HOUSE IS TOO SMALL\n";
                return 0;
            }
            //------------------------------------------仍冰砖
            for(int i=1;i<=n;i++){
                for(int j=1;j<=n;j++){
                    for(int h=1;h<=hm;h++){
                        if((i==hr && j>=hc &&  j<=hc+hy-1) || (i==hr+hx-1 && j>=hc &&  j<=hc+hy-1) || (j==hc && i>=hr &&  i<=hr+hx-1) || (j==hc+hy-1 && i>=hr &&  i<=hr+hx-1) || mp[i][j][h]==2){
                            continue;
                        }
                        if(i<hr || i>hr+hx-1 || j<hc || j>hc+hy-1 || h>maxh){
                            if(mp[i][j][h]){
                                wai++;
                            }
                        }else{
                            if(mp[i][j][h]){
                                nei++;
                            }
                        }
                        if(mp[i][j][h]){
                            mp[i][j][h]=0;
                            cun++;
                        }
                        if(mp[i][j][h+1]){
                            if(!check(i,j,h+1)){
                                del_roof();
                            }
                             memset(vis,0,sizeof(vis));
                        }
                        if(mp[i-1][j][h]){
                            if(!check(i-1,j,h)){
                                del_roof();
                            }
                             memset(vis,0,sizeof(vis));
                        }
                        if(mp[i+1][j][h]){
                            if(!check(i+1,j,h)){
                                del_roof();
                            }
                             memset(vis,0,sizeof(vis));
                        }
                        if(mp[i][j-1][h]){
                            if(!check(i,j-1,h)){
                                del_roof();
                            }
                             memset(vis,0,sizeof(vis));
                        }
                        if(mp[i][j+1][h]){
                            if(!check(i,j+1,h)){
                                del_roof();
                            }
                             memset(vis,0,sizeof(vis));
                        }
                    }
                }
            }
            cout<<nei<<" ICE_BLOCK(S) INSIDE THE HOUSE NEED TO BE REMOVED\n";
            cout<<wai<<" ICE_BLOCK(S) OUTSIDE THE HOUSE NEED TO BE REMOVED\n";
            if(wudingzhale){
                cout<<"SORRY CIRNO,HOUSE IS BROKEN WHEN REMOVING BLOCKS\n";
                return 0;
            }
            // for(int h=hm;h>=1;h--){
            //     for(int i=1;i<=n;i++){
            //         for(int j=1;j<=n;j++){
            //             cout<<mp[i][j][h]<<' ';
            //         }
            //         cout<<'\n';
            //     }
            //     cout<<"\n\n";
            // }
            //--------------------------------------------找个门
            int drx=0,dry=0;
            long long maxcost=1e9,bmc=1e9;
            bool per=false,door_was_ok=false;
            for(int i=hr;i<=hr+hx-1;i++){
                for(int j=hc;j<=hc+hy-1;j++){
                    if(i!=hr && i!=hr+hx-1 && j!=hc && j!=hc+hy-1){
                        continue;
                    }
                    if((i==hr && j==hc) || (i==hr && j==hc+hy-1) || (i==hr+hx-1 && j==hc) || (i==hr+hx-1 && j==hc+hy-1)){
                        continue;
                    }
                    if(mp[i][j][1]==mp[i][j][2] && mp[i][j][1]==0){
                        long long cost_bing=0;
                        for(int k=hr;k<=hr+hx-1;k++){
                            for(int o=hc;o<=hc+hy-1;o++){
                                if(k!=hr && k!=hr+hx-1 && o!=hc && o!=hc+hy-1){
                                    continue;
                                }
                                if((k==hr && o==hc) || (k==hr && o==hc+hy-1) || (k==hr+hx-1 && o==hc) || (k==hr+hx-1 && o==hc+hy-1)){
                                    continue;
                                }
                                for(int h=1;h<=maxh;h++){
                                    if(k==i && o==j && (h==1 || h==2)){
                                        continue;
                                    }
                                    if(!mp[k][o][h]){
                                        cost_bing++;
                                    }
                                }
                            }
                        }
                        const int corner[4][2]={{hr,hc},{hr+hx-1,hc},{hr,hc+hy-1},{hr+hx-1,hc+hy-1}};
                        for(int x=0;x<4;x++){
                            int ni=corner[x][0],nj=corner[x][1];
                            if(ni==i && nj==j){
                                continue;
                            }
                            for(int h=1;h<=maxh;h++){
                                if(mp[ni][nj][h]==0){
                                    cost_bing++;
                                }
                            }
                        }
                        int jv=0;
                        if(i==hr || i==hr+hx-1){
                            int mid1=hc+(hy-1)/2,mid2=hc+hy/2;
                            jv=min(abs(j-mid1),abs(j-mid2));
                        }else{
                            int mid1=hr+(hx-1)/2,mid2=hr+hx/2;
                            jv=min(abs(i-mid1),abs(i-mid2));
                        }
                        if(cost_bing<maxcost || (cost_bing==maxcost && jv<bmc)){
                            maxcost=cost_bing;
                            bmc=jv;
                            drx=i;
                            dry=j;
                            door_was_ok=true;
                            per=false;
                            if(i==hr || i==hr+hx-1){
                                int mid1=hc+(hy-1)/2,mid2=hc+hy/2;
                                if(j==mid1 || j==mid2){
                                    per=true;
                                }
                            }else{
                                int mid1=hr+(hx-1)/2,mid2=hr+hx/2;
                                if(i==mid1 || i==mid2){
                                    per=true;
                                }
                            }
                        }
                    }
                }
            }
            if(!door_was_ok){
                long long maxcost=1e9,bmc=1e9;
                for(int i=hr;i<=hr+hx-1;i++){
                    for(int j=hc;j<=hc+hy-1;j++){
                        if(i!=hr && i!=hr+hx-1 && j!=hc && j!=hc+hy-1){
                            continue;
                        }
                        if((i==hr && j==hc) || (i==hr && j==hc+hy-1) || (i==hr+hx-1 && j==hc) || (i==hr+hx-1 && j==hc+hy-1)){
                            continue;
                        }
                        long long cost_bing=0;
                        if(mp[i][j][1]==0){
                            cost_bing--;
                        }
                        if(mp[i][j][2]==0){
                            cost_bing--;
                        }
                        for(int k=hr;k<=hr+hx-1;k++){
                            for(int o=hc;o<=hc+hy-1;o++){
                                if(k!=hr && k!=hr+hx-1 && o!=hc && o!=hc+hy-1){
                                    continue;
                                }
                                if((k==hr && o==hc) || (k==hr && o==hc+hy-1) || (k==hr+hx-1 && o==hc) || (k==hr+hx-1 && o==hc+hy-1)){
                                    continue;
                                }
                                for(int h=1;h<=maxh;h++){
                                    if(k==i && o==j && (h==1 || h==2)){
                                        continue;
                                    }
                                    if(!mp[k][o][h]){
                                        cost_bing++;
                                    }
                                }
                            }
                        }
                        const int corner[4][2]={{hr,hc},{hr+hx-1,hc},{hr,hc+hy-1},{hr+hx-1,hc+hy-1}};
                        for(int x=0;x<4;x++){
                            int ni=corner[x][0],nj=corner[x][1];
                            if(ni==i && nj==j){
                                continue;
                            }
                            for(int h=1;h<=maxh;h++){
                                if(mp[ni][nj][h]==0){
                                    cost_bing++;
                                }
                            }
                        }
                        int jv=0;
                        if(i==hr || i==hr+hx-1){
                            int mid1=hc+(hy-1)/2,mid2=hc+hy/2;
                            jv=min(abs(j-mid1),abs(j-mid2));
                        }else{
                            int mid1=hr+(hx-1)/2,mid2=hr+hx/2;
                            jv=min(abs(i-mid1),abs(i-mid2));
                        }
                        if(cost_bing<maxcost || (cost_bing==maxcost && jv<bmc)){
                            maxcost=cost_bing;
                            bmc=jv;
                            drx=i;
                            dry=j;
                        }
                    }
                }
                if(mp[drx][dry][1]!=0){
                    mp[drx][dry][1]=4;
                    cun++;
                }else{
                    mp[drx][dry][1]=3;
                }
                if(mp[drx][dry][2]!=0){
                    mp[drx][dry][2]=4;
                    cun++;
                }else{
                    mp[drx][dry][2]=3;
                }
            }else{
                mp[drx][dry][1]=mp[drx][dry][2]=3;
            }
            //---------------------------------------------看空缺
            long long sum=0;
            for(int i=hr;i<=hr+hx-1;i++){
                for(int j=hc;j<=hc+hy-1;j++){
                    if((i==hr && j==hc) || (i==hr && j==hc+hy-1) || (i==hr+hx-1 && j==hc) || (i==hr+hx-1 && j==hc+hy-1)){
                        for(int k=1;k<=maxh;k++){
                            if(!mp[i][j][k] && (mp[i][j+1][k]==3 || mp[i+1][j][k]==3 || mp[i][j-1][k]==3 || mp[i-1][j][k]==3)){
                                sum++;
                            }
                        }
                        continue;
                    }
                    if(i!=hr && i!=hr+hx-1 && j!=hc && j!=hc+hy-1){
                        continue;
                    }
                    for(int k=1;k<=maxh;k++){
                        if(i==drx && j==dry && (k==1 || k==2)){
                            continue;
                        }
                        if(mp[i][j][k]==0){
                            sum++;
                        }
                    }
                }
            }
            if(sum>cun){
                cout<<"SORRY CIRNO,NOT ENOUGH ICE_BLOCKS TO FIX THE WALL\n";
                return 0;
            }
            cout<<"GOOD JOB CIRNO,SUCCESSFULLY BUILT THE HOUSE\n";
            //------------------------------------------------判完美
            bool flagw=false,flagc=false;
            if(door_was_ok){
                cout<<"DOOR IS OK\n";
            }else{
                cout<<"HOUSE HAS NO DOOR\n";
            }
            if(sum>0){
                cout<<"WALL NEED TO BE FIXED\n";
            }else{
                flagw=true;
                cout<<"WALL IS OK\n";
            }
            int csum=0;
            if(check_corner(drx,dry)){
                flagc=true;    
                cout<<"CORNER IS OK\n";
            }else{
                cout<<"CORNER NEED TO BE FIXED\n";
                const int corner[4][2]={{hr,hc},{hr+hx-1,hc},{hr,hc+hy-1},{hr+hx-1,hc+hy-1}};
                for(int h=1;h<=maxh;h++){
                    for(int x=0;x<4;x++){
                        int i=corner[x][0],j=corner[x][1];
                        if(mp[i][j][h]==0 && mp[i][j+1][h]!=3 && mp[i+1][j][h]!=3 && mp[i][j-1][h]!=3 && mp[i-1][j][h]!=3){
                            csum++;
                        }
                    }
                }
                if(cun-sum<csum){
                    csum=cun-sum;
                }
            }
            cout<<"CIRNO FINALLY HAS "<<cun-sum-csum<<" ICE_BLOCK(S)\n";
            if(per && flagw && flagc && nei==0 && wai==0){
                cout<<"CIRNO IS PERFECT!\n";
            }
        }
    }
    return 0;
}
```
