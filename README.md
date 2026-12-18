# Minecraft in Python in a Nutshell 🧱

A fully functional 3D Minecraft clone compressed into **exactly one line of Python code**. Build and destroy blocks in a 3D world with a first-person controller.

No `node`, `npm`, `git`, or heavy engines required. **Just pure Python.**

---

## 🚀 How to Run

You only need **Python 3** installed on your computer to run this game.

### 1. Install the 3D Engine
Open your terminal (Command Prompt, PowerShell, or Terminal on Mac/Linux) and install the lightweight 3D engine dependency:
```bash
pip install ursina
```

### 2. Run the Game
Execute the single-line script directly using Python:
```bash
python main.py
```

---

## 🎮 Controls

* **`W`, `A`, `S`, `D`** : Move around
* **`Spacebar`** : Jump
* **`Left Mouse Click`** : Place a new block
* **`Right Mouse Click`** : Destroy a block
* **`Escape (Esc)`** : Exit the game

---

## ⚙️ The One-Liner Source Code

This is the entire game logic packed inside `main.py`:

```python
python -c 'exec("from ursina import *\nfrom ursina.prefabs.first_person_controller import FirstPersonController\nimport random, json, os\napp=Ursina()\nblocks={}; entity_pos={}; bag=[64,64,64,64,64,0]; selected=[0]; mobs=[]; mob_entities={}; mob_cooldowns={}; hp=[20]; hunger=[100]; food=[0]; heights={}; hunger_clock=[0]; world_clock=[0]\npalette=[color.rgb(75,150,60),color.rgb(130,85,50),color.rgb(105,105,110),color.rgb(130,90,55),color.rgb(60,135,55),color.rgb(190,155,100)]\ndef voxel(p,t):\n p=tuple(map(int,p))\n if p not in blocks:\n  b=Entity(model=\"cube\",position=p,texture=\"white_cube\",color=palette[t],collider=\"box\"); blocks[p]=(b,t); entity_pos[b]=p\nfor x in range(-10,11):\n for z in range(-10,11):\n  h=round(sin(x*.24)*2+cos(z*.2)*2+sin((x+z)*.12)); heights[(x,z)]=h\n  for y in range(-6,h+1): voxel((x,y,z),0 if y==h else 1 if y>h-3 else 2)\n  if random.random()<.025:\n   for y in range(h+1,h+5): voxel((x,y,z),3)\n   for dx in range(-1,2):\n    for dz in range(-1,2):\n     for dy in range(3,5): voxel((x+dx,h+dy,z+dz),4)\n   voxel((x,h+5,z),4)\nplayer=FirstPersonController(position=(0,8,0),speed=6,gravity=1); Sky(); sun=DirectionalLight(); sun.rotation=(45,-45,0)\nhud=Text(position=(-.86,.46),scale=1)\ndef refresh(): hud.text=\"HP \"+str(hp[0])+\" Hunger \"+str(hunger[0])+\" Food \"+str(food[0])+\" | 1 Grass \"+str(bag[0])+\" 2 Dirt \"+str(bag[1])+\" 3 Stone \"+str(bag[2])+\" 4 Wood \"+str(bag[3])+\" 5 Leaves \"+str(bag[4])+\" 6 Planks \"+str(bag[5])+\" | C craft E eat Shift sprint F5 save F9 load\"\nrefresh()\nfor n in range(4):\n x=random.randint(-9,9); z=random.randint(-9,9)\n if abs(x)+abs(z)>4:\n  e=Entity(model=\"cube\",color=color.rgb(80,175,75),scale=(.8,1.8,.8),position=(x,heights[(x,z)]+1,z),collider=\"box\"); mobs.append(e); mob_entities[e]=True; mob_cooldowns[e]=0\ndef mine():\n h=raycast(camera.world_position,camera.forward,distance=6,ignore=[player])\n if h.hit and h.entity in entity_pos:\n  p=entity_pos.pop(h.entity); _,t=blocks.pop(p); bag[t]+=1; destroy(h.entity); refresh()\n elif h.hit and h.entity in mob_entities:\n  mobs.remove(h.entity); mob_entities.pop(h.entity,None); mob_cooldowns.pop(h.entity,None); destroy(h.entity); food[0]+=1; refresh()\ndef place():\n h=raycast(camera.world_position,camera.forward,distance=6,ignore=[player])\n if h.hit:\n  p=h.world_point+h.world_normal*.5; q=(round(p.x),round(p.y),round(p.z)); t=selected[0]\n  if q not in blocks and Vec3(*q).distance(player.position)>1.5 and bag[t]>0: voxel(q,t); bag[t]-=1; refresh()\ndef save():\n with open(\"voxel_save.json\",\"w\") as f: json.dump({\"blocks\":[[x,y,z,t] for (x,y,z),(b,t) in blocks.items()],\"bag\":bag,\"hunger\":hunger[0],\"hp\":hp[0],\"food\":food[0]},f)\ndef load():\n if os.path.exists(\"voxel_save.json\"):\n  with open(\"voxel_save.json\") as f: d=json.load(f)\n  for b,t in list(blocks.values()): destroy(b)\n  blocks.clear(); entity_pos.clear()\n  for x,y,z,t in d[\"blocks\"]: voxel((x,y,z),t)\n  bag[:]=d.get(\"bag\",[64,64,64,64,64,0])[:6]; bag.extend([0]*(6-len(bag))); hunger[0]=d.get(\"hunger\",100); hp[0]=d.get(\"hp\",20); food[0]=d.get(\"food\",0); refresh()\ndef update():\n world_clock[0]+=time.dt; sun.rotation_y=world_clock[0]*3; player.speed=9 if held_keys[\"shift\"] else 6\n hunger_clock[0]+=time.dt*(2 if held_keys[\"shift\"] else 1)\n if hunger_clock[0]>=20:\n  hunger[0]=max(0,hunger[0]-1); hunger_clock[0]=0\n if hunger[0]==0: hp[0]=max(0,hp[0]-time.dt)\n if hp[0]<=0: hp[0]=20; hunger[0]=50; player.position=(0,8,0); refresh()\n for e in list(mobs):\n  d=e.position.distance(player.position); mob_cooldowns[e]=max(0,mob_cooldowns[e]-time.dt)\n  if d<14:\n   e.look_at(Vec3(player.x,e.y,player.z))\n   if d>1.7: e.position+=e.forward*time.dt*1.3\n   elif mob_cooldowns[e]==0:\n    hp[0]=max(0,hp[0]-2); mob_cooldowns[e]=1; refresh()\n    if hp[0]<=0: hp[0]=20; hunger[0]=50; player.position=(0,8,0)\ndef input(k):\n if k==\"left mouse down\": mine()\n elif k==\"right mouse down\": place()\n elif k in (\"1\",\"2\",\"3\",\"4\",\"5\",\"6\"): selected[0]=int(k)-1; refresh()\n elif k==\"c\" and bag[3]>0: bag[3]-=1; bag[5]+=4; refresh()\n elif k==\"e\" and food[0]>0: food[0]-=1; hunger[0]=min(100,hunger[0]+25); refresh()\n elif k==\"f5\": save()\n elif k==\"f9\": load()\napp.run()")'
```
