# Smart-Traffic-Management-System
import streamlit as st
import pandas as pd

st.set_page_config(
    page_title="Smart Traffic Management",
    page_icon="🚦"
)

st.title("🚦 Smart Traffic Management System")

st.write(
    "A smart application to manage traffic signals "
    "based on vehicle density."
)

st.subheader("Enter Traffic Details")

roads = ["North Road", "South Road",
         "East Road", "West Road"]

traffic_data = []

for road in roads:

    st.write(f"### {road}")

    vehicles = st.number_input(
        f"Number of vehicles on {road}",
        min_value=0,
        max_value=500,
        value=50,
        key=road
    )

    traffic_data.append({
        "Road": road,
        "Vehicles": vehicles
    })


if st.button("Analyze Traffic"):

    df = pd.DataFrame(traffic_data)

    st.subheader("Traffic Analysis")

    # Calculate traffic density
    total = df["Vehicles"].sum()

    if total == 0:
        st.warning("No vehicles detected.")
    else:
        df["Traffic Percentage"] = (
            df["Vehicles"] / total
        ) * 100

        # Calculate recommended signal duration
        df["Green Signal Time"] = (
            20 + df["Traffic Percentage"] * 0.6
        ).round(2)

        st.dataframe(df)

        # Identify highest traffic road
        busiest_road = df.loc[
            df["Vehicles"].idxmax()
        ]

        st.success(
            f"Highest traffic: {busiest_road['Road']}"
        )

        st.subheader("Traffic Signal Recommendations")

        for _, row in df.iterrows():

            if row["Vehicles"] > 100:
                status = "High Traffic"
            elif row["Vehicles"] > 50:
                status = "Medium Traffic"
            else:
                status = "Low Traffic"

            st.write(
                f"🚦 {row['Road']}: {status} | "
                f"Suggested green time: "
                f"{row['Green Signal Time']} seconds"
            )

        st.info(
            "This is a traffic simulation project. "
            "It does not control real traffic signals."
        )
