Welcome to the Super-Deliveries-API wiki!
def print_logo(current_user, office):
    clear_window()
    print(f' _________                                   ________            .__   .__                        .__\n'
        f'/   _____/ __ __  ______    ____  _______    \______ \    ____   |  |  |__|___  __  ____   _______ |__|  ____     ______\n'
        f'\_____  \ |  |  \ \____ \ _/ __ \ \_  __ \    |    |  \ _/ __ \  |  |  |  |\  \/ /_/ __ \  \_  __ \|  |_/ __ \   /  ___/\n'
        f'/        \|  |  / |  |_> > \  ___/ |  | \/    |    `   \ \  ___/ |  |__|  | \   /  \  ___/  |  | \/|  | \  ___/  \___ \ \n'
        f'/_______ /|____/  |   __/   \___  >|__|      /_______  /  \___  >|____/|__|  \_/    \___  > |__|   |__|  \___  > /____  >\n'
        f'       \/         |__|          \/                   \/       \/                        \/                   \/       \/\n')
    print(f'\033[94mSuper Deliveries\033[0m system version 1.0 @ \033[92m{office}\033[0m.')
    if addresses.database:
        print(f'Database online!')
    print(f'Super Deliveries utilizes the Dynamic Knapsack solution with custom mods and a fusion of the A* search algorithm and custom logic,\n'
          f'providing shortest possible route instantly. Addresses and orders are loaded from a SQLite database.')
    print(f'\nWelcome back {current_user}.\n\n')

print(f'\n\nThe \033[92mgreen\033[0m text is where the office is located. The \033[93myellow\033[0m number is the first delivery. Follow the \033[94mblue *\033[0m to see the path the program traveled from the office.\n'
      f'The distance between adjacent addresses can differ depending on address, even though it may appear to be the same between all addresses. The distance is provided by the graph the program use.\n'
      f'\nThe path shown above is the most optimized one the program use; First it chooses a direction proceeding a direction without deliveries (if any). Then it travels clockwise.\n'
      f'Secondly, it looks for the nearest target, as long as that target is in the current direction.\n'
      f'Third, after delivering the last order in the current direction, it visits the closest target in next clockwise direction, and then repeats the second stage. Unless there are no deliveries left.\n'
      f'Since the first direction was proceeding one without deliveries (if any such existed), the route will skip as many empty areas as possible.\n'
      f'The route finally returns to base. The distance is calculated below for this route, called the \033[94mSuper Deliveries\033[0m route, as well as for other routes. All routes returns to base in the end.\n'
      f'\nDistance for delivering orders one by one, going back and forth from office: {total_distance_by_foot} kilometers.\n'
      f'Distance for route sorted after shortest distance from office:               {total_distance_by_shortest} kilometers. Saved {total_distance_by_foot - total_distance_by_shortest} kilometers of traveling!\n'
      f'Distance for route sorted by direction:                                      {total_distance_by_direction} kilometers. Saved {total_distance_by_foot - total_distance_by_direction} kilometers of traveling!\n'
      f'Distance for route optimized by \033[94mSuper Deliveries:                            {total_distance_by_super}\033[0m kilometers. Saved \033[94m{total_distance_by_foot - total_distance_by_super}\033[0m kilometers of traveling!\n'
      f'\nThis copy of the program has run {str(program_runs[0])} times. Of the three methods, Super Deliveries has found the fastest route {str(counter_super_best[0])} times!')