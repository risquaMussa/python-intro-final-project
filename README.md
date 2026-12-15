# Country Information Search and Population Visualization Tool

This project is a Python command-line application that retrieves country information from the REST Countries API. Users can search for a country and view its capital, region, population, and area.

## API

This project uses the [API Name] REST Countries API v5 API.

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/risquaMussa/python-intro-final-project.git

   cd python-intro-final-project
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # macOS/Linux
   # .venv\Scripts\activate       # Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

```bash
python main.py
```

When the program starts, the user is prompted:

1. Enter a country name:

The user can type a country name, such as Japan, China, or Germany. The program searches the REST Countries API and displays the country's name, capital, region, population, and area.

If the country is not found, the program displays a message saying "Country not found."

2. Enter a region to view its population chart:

After the country search, the program asks the user to enter a region, such as Asia, Europe, or Africa.

The program retrieves countries from the selected region and creates a bar chart comparing their populations. The chart displays countries from highest to lowest population, with population values shown in millions.

The chart is displayed on the screen and saved as country_population.png in the project folder.

## CLI Interactions

The application allows users to:

- Enter a country name to search for information.
- View the country's capital, region, population, and area.
- Search using different country names.
- Enter a region, such as Asia, Europe, or Africa, to generate a population chart.

If a country is not found, the application displays a message.

## Visualization

For Week 11, I chose **Option A – Data Visualization with Matplotlib**.

I extended my project by adding a population visualization feature. Users can enter a region, and the application generates a bar chart comparing the populations of countries in that region.

The chart:
- Displays countries from highest to lowest population.
- Shows population in millions.
- Includes a descriptive title and labeled axes.
- Uses rotated country labels for readability.
- Saves the chart as `country_population.png`.

I chose a bar chart because it makes it easier to compare population sizes between countries and identify which countries have the largest populations.

## Video Demonstration

In this video, I demonstrate how the country search tool works and show the population visualization feature. I also explain one technical decision I made while developing the project.

**Watch my project demonstration:** [Click here to watch](https://www.loom.com/share/26166641b5df4b948d24a24c56ce0462)

## Technologies Used

- Python
- REST Countries API v5
- Requests
- Matplotlib
- python-dotenv

## Future Improvements

In the future, I would like to add:
- CSV export functionality.
- More chart customization options.
- Additional ways to filter and explore country information.

