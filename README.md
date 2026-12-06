from std.collections import Id, Table

struct Sirfrancais:
    name: str
    health = 100 where health >= 0

struct World:
    chars = Table[Sirfrancais]()

error TargetGone:
    target: Id[Sirfrancais]

## Hits a char for 10, or fails if it's gone.
export def attack(ref world: World, target: Id[Sirfrancais]) fails TargetGone:
    c = world.chars.get(target) else fail TargetGone(target)
    world.chars[target] = copy(c, health=max(c.health - 10, 0))

def main(stdout: Stdout):
    mut world = World()
    me = world.chars.add(Sirfrancais(name="Sirfrancais"))
    _ = world.chars.add(Sirfrancais(name="owl", health=5))
    attack(ref world, me)?

    alive = [c for c in world.chars if c.health > 0]
    stdout.print(sum(c.health for c in alive))   
